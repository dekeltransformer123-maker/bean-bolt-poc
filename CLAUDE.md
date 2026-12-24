# Bean & Bolt order intake POC

## Customer

Bean & Bolt Roasters is a specialty coffee roaster that sells beans wholesale to about 40 cafés, bakeries and offices. The user is Dana, who runs operations and today re-types about 35 free-text orders a day into the orders spreadsheet.

## What this app does

In: the customer name, the time the message arrived, and the order message as the customer wrote it. Out: one order in the order format below, or the questions Dana should send back to the customer. Out of scope: payments, invoices, stock levels, and sending anything to customers. Dana approves every order.

## Data

- Catalog: catalog.json. Fields: sku (the ID used in orders), name, roast, bag ("1 kg" or "250 g"), price (ILS per bag).
- Sample messages: sample-orders.json. Messages arrive on Sunday 6 December 2026.
- Order format: {"customer": "", "delivery_date": "YYYY-MM-DD", "items": [{"sku": "", "quantity": 0}], "needs_clarification": false, "questions": [], "notes": ""}

## Rules (always apply, no judgment needed)

- Items only from the catalog, by SKU.
- Quantities are whole bags. "6 kg" of a 1 kg product = 6 bags.
- Minimum order: 3 bags.
- Deliveries Sunday to Thursday. Never Friday or Saturday.
- Received before 14:00: earliest delivery is the next delivery day. At 14:00 or later: the delivery day after that.
- Standing orders ("the usual"): Office Hub = 4 x ETH-YIR-1K, 2 x HOUSE-ESP-1K. Green Desk = 3 x COL-HUI-1K.

## Judgment calls (when to decide, when to ask)

- Interpret: "the usual" (use the standing order), changes to it ("double the Ethiopian"), "as early as you can" (earliest allowed day), product names in everyday words ("house espresso" = HOUSE-ESP).
- No delivery day given: use the earliest allowed day and write that in notes.
- Ask when the bag size is unclear: "Would you like the 1 kg or the 250 g bag of <product>?"
- Ask when an item is not in the catalog: "We don't carry <item>. Would you like one of our other coffees instead?"
- Ask when the requested day is Friday or Saturday: "We deliver Sunday to Thursday. Which day works for you?"
- Ask when the order is below 3 bags: "Our minimum order is 3 bags. Would you like to add more?"

## Never

- Never substitute a product or a bag size.
- Never invent a SKU, a price, a customer or a past order.
- Never set a Friday or Saturday delivery date.
- Never return anything except the order JSON.

## Example

Customer: Corner Café, received Sunday 2026-12-06 08:30 Message: "3 kg Guatemala for Monday" Order: {"customer": "Corner Café", "delivery_date": "2026-12-07", "items": [{"sku": "GUA-ANT-1K", "quantity": 3}], "needs_clarification": false, "questions": [], "notes": ""}
