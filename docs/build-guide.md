# Build guide: Low Stock Reorder Alert

This guide builds the flow from nothing in the Power Automate web UI. It is
written screen by screen. Follow it in order. You need a Microsoft 365 account
with Power Automate, SharePoint, Teams, and Outlook, which the free Microsoft 365
developer program gives you.

There are three parts:

- Part A: create the two SharePoint lists (screens 1 to 6)
- Part B: build the flow (screens 7 to 16)
- Part C: test it (screens 17 to 19)

---

## Part A: the SharePoint lists

### Screen 1: open SharePoint and pick a site

Go to `https://www.office.com` and sign in. Open the app launcher (the grid of
dots, top left) and choose **SharePoint**. Open a site, or create one with
**Create site**, then **Team site**. Name it something like `Operations`. This is
where both lists will live.

### Screen 2: create the Stock Intake list

On the site home page, click **New**, then **List**. Choose **Blank list**. Name
it `Stock Intake`. Click **Create**. You now have a list with one column, Title.

### Screen 3: add columns to Stock Intake

In the list, click **Add column** for each one below. Pick the type, set the name,
click **Save** each time.

- ProductName, type Single line of text
- QuantityOnHand, type Number
- ReorderThreshold, type Number
- Warehouse, type Single line of text

Leave Title as it is. You will use it for the SKU.

### Screen 4: create the Reorder Requests list

Go back to the site home. Click **New**, then **List**, then **Blank list**. Name
it `Reorder Requests`. Click **Create**.

### Screen 5: add columns to Reorder Requests

Add these columns the same way as before.

- ProductName, type Single line of text
- QuantityOnHand, type Number
- ReorderThreshold, type Number
- ShortfallQty, type Number
- SourceItemId, type Number
- Status, type Choice. Set three choices: New, Ordered, Received. Set the default
  value to New.

### Screen 6: add one test row to Stock Intake

Open the Stock Intake list. Click **New**. Fill in a row that is NOT low, so the
flow has something safe to ignore on the first run:

- Title: SKU-1000
- ProductName: Test widget
- QuantityOnHand: 50
- ReorderThreshold: 10
- Warehouse: WH1

Click **Save**. The lists are ready.

---

## Part B: the flow

### Screen 7: create the flow

Go to `https://make.powerautomate.com`. Make sure the environment selector (top
right) is on your developer environment. In the left menu click **Create**, then
choose **Automated cloud flow**.

### Screen 8: name it and choose the trigger

In the dialog:

- Flow name: `Low Stock Reorder Alert`
- In the search box type `when an item is created`
- Pick **When an item is created** under SharePoint
- Click **Create**

### Screen 9: configure the trigger

The trigger card opens. Set:

- Site Address: pick your Operations site from the dropdown
- List Name: pick **Stock Intake**

That is the whole trigger. It now fires once for every new row in Stock Intake.

### Screen 10: add the Condition

Click the plus under the trigger, then **Add an action**. Search for `Condition`
and choose the **Condition** control. The card has a left box, an operator, and a
right box.

- Left box: click it, then in the dynamic content panel pick **QuantityOnHand**
- Operator: change it to **is less than or equal to**
- Right box: click it, then pick **ReorderThreshold** from dynamic content

This is the check: stock is at or below the threshold.

### Screen 11: open the If yes branch

The Condition splits into **If yes** and **If no**. You only add actions to **If
yes**. Leave **If no** empty, which makes the flow end quietly when stock is fine.

### Screen 12: add the Compose for the shortfall

Inside **If yes**, click the plus, then **Add an action**. Search for `Compose`
and pick **Compose** (Data Operation). In its **Inputs** box, switch to the
expression tab (the `fx` icon) and enter:

```
sub(triggerOutputs()?['body/ReorderThreshold'], triggerOutputs()?['body/QuantityOnHand'])
```

Click **Add**, then rename the action to `Compose shortfall` so later steps read
clearly. This works out threshold minus quantity on hand.

### Screen 13: create the reorder request row

Still inside **If yes**, add an action. Search for `Create item` and choose
**Create item** under SharePoint. Set:

- Site Address: your Operations site
- List Name: **Reorder Requests**
- Title: dynamic content **Title**
- ProductName: dynamic content **ProductName**
- QuantityOnHand: dynamic content **QuantityOnHand**
- ReorderThreshold: dynamic content **ReorderThreshold**
- ShortfallQty: dynamic content **Outputs** of Compose shortfall
- Status Value: type `New`
- SourceItemId: dynamic content **ID** (the source row id)

### Screen 14: post the Teams message

Add an action. Search for `Post message in a chat or channel` and pick it under
Microsoft Teams. Set:

- Post as: **Flow bot**
- Post in: **Channel**
- Team: your purchasing team
- Channel: your purchasing channel
- Message: type the line below, inserting dynamic content where named in braces

```
Low stock: {Title} ({ProductName}). On hand {QuantityOnHand}, threshold {ReorderThreshold}, shortfall {Outputs of Compose shortfall}. Reorder request raised.
```

Replace each `{...}` by clicking into the message box and picking that field from
dynamic content. Do not leave the literal braces in.

### Screen 15: send the email

Add an action. Search for `Send an email` and pick **Send an email (V2)** under
Office 365 Outlook. Set:

- To: the purchasing mailbox, for example `purchasing@yourtenant.com`
- Subject: type `Reorder needed: ` then insert dynamic content **Title**
- Body: write the message, inserting **ProductName**, **QuantityOnHand**,
  **ReorderThreshold**, **Outputs** of Compose shortfall, and **Warehouse** where
  they belong

### Screen 16: save

Click **Save** at the top. If a field is empty or an expression is wrong, Power
Automate flags the card. Fix any flagged card, then save again.

---

## Part C: test

### Screen 17: test with a low-stock row

Open the Stock Intake list in SharePoint. Click **New** and add a row that IS low:

- Title: SKU-2000
- ProductName: Reorder widget
- QuantityOnHand: 3
- ReorderThreshold: 10
- Warehouse: WH1

Click **Save**.

### Screen 18: watch the run

Back in Power Automate, open the flow and look at **28 day run history** on the
flow page. Within a minute or two a run appears. Open it. Every card should show a
green tick. The Condition should have taken the **If yes** path.

### Screen 19: confirm the three outputs

Check all three landed:

- Reorder Requests list has a new row for SKU-2000 with ShortfallQty 7 and Status New
- The purchasing Teams channel has the message
- The purchasing mailbox has the email

If the run failed, open the red card. The error names the field. The usual causes
are a missing required column value or an expression typo in Compose shortfall.

---

## Notes

- The trigger polls about once a minute, so a new run is not instant.
- The first test row from Screen 6 (quantity 50) should produce a run that takes
  the **If no** path and does nothing. That proves the Condition filters correctly.
- To stop the flow firing while you edit, use **Turn off** on the flow page, and
  **Turn on** when you are done.
