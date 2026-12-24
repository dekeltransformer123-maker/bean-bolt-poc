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
Sample ID:
Expected order:
Question to the customer:
Why this is correct:

## Case 3: out of catalog
Sample ID:
Expected order:
Question to the customer:
Why this is correct:
