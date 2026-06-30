# Low Stock Reorder Alert (Power Automate)

An event-driven cloud flow that watches a SharePoint inventory list for new
stock-count rows, checks each row against its reorder threshold, and when stock
is low it raises a reorder request and notifies the purchasing team in Teams and
by email.

This project is a Power Automate rebuild of one of the automation pipelines I
have run in production. It uses standard connectors only, so it runs on a
standard Power Automate plan with no premium licensing. For how my earlier build
maps onto Power Automate, see the mapping section near the end of this README.

## Diagram

![Logical flow of the Low Stock Reorder Alert](docs/flow-diagram.svg)

The image above is a reference diagram of the flow's logic. It is not a screenshot
of a live run. This repository documents the flow as a complete build
specification: the README, the step by step build guide in `docs`, and
`flow-definition.json` together let a reviewer follow exactly how the flow is
constructed, screen by screen, and rebuild it in their own tenant.

A live screenshot and a Loom walkthrough can be added once the flow is built in a
Microsoft 365 tenant. The slots are reserved here:

- Screenshot (to add): `docs/screenshots/flow-overview.png`
- Loom (to add): `https://www.loom.com/share/REPLACE_WITH_YOUR_LINK`

## The business problem

In a warehouse, stock counts get logged throughout the day. When an item drops
to or below its reorder point, someone has to notice, raise a reorder, and tell
purchasing. If that step is manual it gets missed, and missed reorders turn into
stockouts.

This flow removes the manual watch step. Every new stock-count row is checked the
moment it is created. If the item is low, the reorder request is written down in
one place and the purchasing team is told straight away, with no person needed in
the loop.

## What the flow does

1. A new row is created in the **Stock Intake** SharePoint list.
2. The flow reads the quantity on hand and the reorder threshold from that row.
3. It checks: is quantity on hand at or below the threshold?
4. If yes:
   - It works out the shortfall (threshold minus quantity on hand).
   - It creates a row in the **Reorder Requests** SharePoint list with status New.
   - It posts a message to the purchasing channel in Teams.
   - It sends an email to the purchasing mailbox.
5. If no, the flow ends and does nothing.

## Trigger and actions

| Step | Type | Connector | What it does |
|------|------|-----------|--------------|
| When an item is created | Trigger | SharePoint | Fires once per new row in Stock Intake |
| Condition | Control | (built in) | Quantity on hand is at or below threshold |
| Compose shortfall | Data operation | (built in) | Threshold minus quantity on hand |
| Create item | Action | SharePoint | Writes a row to Reorder Requests |
| Post message in a channel | Action | Microsoft Teams | Tells the purchasing channel |
| Send an email (V2) | Action | Office 365 Outlook | Emails the purchasing mailbox |

All six are standard connectors. None are premium, so the flow runs on the free
developer plan.

## SharePoint lists

### Stock Intake (the source list, watched by the trigger)

| Column | Type | Notes |
|--------|------|-------|
| Title | Single line of text | Used as the SKU |
| ProductName | Single line of text | |
| QuantityOnHand | Number | |
| ReorderThreshold | Number | |
| Warehouse | Single line of text | |

### Reorder Requests (the destination list, written by the flow)

| Column | Type | Notes |
|--------|------|-------|
| Title | Single line of text | SKU, copied from the source row |
| ProductName | Single line of text | |
| QuantityOnHand | Number | |
| ReorderThreshold | Number | |
| ShortfallQty | Number | Threshold minus quantity on hand |
| Status | Choice | New, Ordered, Received. Default New |
| SourceItemId | Number | The ID of the source row, for tracing |

## How my n8n experience maps to Power Automate

Before this, I built nine automation pipelines in n8n, connecting warehouse and
retail databases to Microsoft Dynamics 365 over REST APIs and OAuth 2.0. This
section shows how that experience carries directly onto Power Automate. The logic
of the flow is identical. Only the building blocks change, and most of the change
is work the connector now does for me.

This is the one place in the project where n8n is named. The flow itself, the
build guide, and the flow definition are written purely in Power Automate terms.

| n8n node (my earlier build) | Power Automate equivalent | What changes |
|----------|---------------------------|-------|
| Microsoft SharePoint Trigger (or Schedule + HTTP poll) | When an item is created (SharePoint trigger) | n8n polls or uses a webhook. Power Automate runs the same poll for you behind the trigger, so there is no schedule node to maintain |
| IF node | Condition control | Same true and false branches |
| Set node / Function node | Compose action with an expression | The shortfall sum moves from a Function node to a `sub()` expression in a Compose |
| HTTP Request node (POST to SharePoint REST API) | Create item (SharePoint action) | n8n hand-builds the REST call and headers. The Power Automate connector wraps the same call, so there is no URL or body to write |
| Microsoft Teams node | Post message in a chat or channel (Teams action) | Direct one to one mapping |
| Send Email / SMTP node | Send an email V2 (Office 365 Outlook action) | Direct one to one mapping |
| Generic OAuth2 credential | Connection reference | n8n stores client id, secret, and token URL per credential. Power Automate holds the OAuth connection for you, so the flow references a connection rather than raw secrets |
| Error Trigger / NoOp on failure | Configure run after, or a Terminate action | Per-action failure handling instead of a separate error workflow |

The headline difference: in n8n I wrote the REST calls, headers, and OAuth setup
by hand. In Power Automate the connector does that, so the work moves from
plumbing to logic.

## Files in this repo

```
power-automate-reorder-alert/
  README.md                     this file
  flow-definition.json          logical structure of the flow, for reference
  docs/
    build-guide.md              step by step build guide for the web UI
    flow-diagram.svg            logical flow diagram, shown above
    screenshots/
      flow-overview.png         slot for a live screenshot, to add later
```

## How to build it

Follow `docs/build-guide.md`. It walks through the Power Automate web UI one
screen at a time, including the two SharePoint lists you need first.

## Connectors and licensing

| Connector | Tier | Plan needed |
|-----------|------|-------------|
| SharePoint | Standard | Free developer plan |
| Microsoft Teams | Standard | Free developer plan |
| Office 365 Outlook | Standard | Free developer plan |

No premium connectors, no Dataverse, no custom connector. Everything here runs on
a Microsoft 365 developer tenant at no cost.
