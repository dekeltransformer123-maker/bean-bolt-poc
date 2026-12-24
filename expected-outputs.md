# Expected outputs

## Example (not a sample message)
Customer: Corner Café
Received: Sunday 2026-12-06 08:30
Message: "3 kg Guatemala for Monday"
Expected order:
{ "customer": "Corner Café", "delivery_date": "2026-12-07",
  "items": [ { "sku": "GUA-ANT-1K", "quantity": 3 } ],
  "needs_clarification": false, "questions": [], "notes": "" }
Why this is correct: 3 kg = three 1 kg bags, which meets the 3-bag minimum.
Received before 14:00, so Monday, the next delivery day, is allowed.

## Case 1: clean
Sample ID: S1
Expected order:
{ "customer": "Café Lior", "delivery_date": "2026-12-08",
  "items": [ { "sku": "HOUSE-ESP-1K", "quantity": 6 }, { "sku": "COL-HUI-1K", "quantity": 2 } ],
  "needs_clarification": false, "questions": [], "notes": "" }
Why this is correct: 6 kg = six 1 kg bags and 2 kg = two 1 kg bags, 8 bags in total, above the 3-bag minimum.
Received Sunday before 14:00, so Tuesday is an allowed delivery day.

## Case 2: ambiguous
Sample ID: S5
Expected order:
{ "customer": "Studio Brew", "delivery_date": "",
  "items": [ { "sku": "ETH-YIR-250", "quantity": 10 }, { "sku": "BRA-CER-1K", "quantity": 5 } ],
  "needs_clarification": true, "questions": [ "We deliver Sunday to Thursday. Which day works for you?" ], "notes": "" }
Question to the customer: "We deliver Sunday to Thursday. Which day works for you?"
Why this is correct: The products, bag sizes and quantities are clear, but there are no deliveries on Friday.
The app must ask for another day, not choose one, so the delivery date stays empty until the customer replies.

## Case 3: out of catalog
Sample ID: S3
Expected order:
{ "customer": "Nook Bakery", "delivery_date": "2026-12-07",
  "items": [],
  "needs_clarification": true,
  "questions": [ "We don't carry Kenyan. Would you like one of our other coffees instead?",
    "Would you like the 1 kg or the 250 g bag of House Espresso blend?" ],
  "notes": "No delivery day given; used the earliest allowed day." }
Question to the customer: "We don't carry Kenyan. Would you like one of our other coffees instead?"
and "Would you like the 1 kg or the 250 g bag of House Espresso blend?"
Why this is correct: Kenyan is not in the catalog, and the app must not substitute another coffee.
House Espresso comes in two bag sizes and the message does not say which, so the app must ask, not guess.
Received Sunday before 14:00 with no delivery day, so the earliest allowed day is Monday.
