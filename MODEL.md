## The date (15 December 2026).
The new node: PurchasingGroup, keyed on code, with the uniqueness constraint purchasing_group_key.
The new relationship: (PurchaseOrder)-[:BELONGS_TO]->(PurchasingGroup).
A note that purchasingGroup is still stored as a string on PurchaseOrder, so the data is held in two places.
A note that the counts doubled when the undirected pattern ()-[r]-() was used, and that all future counts use the directed pattern ()-[r]->().
The validation results: 3 groups, 40 BELONGS_TO, no rows from either validation query, and matching baseline counts.

## Step 3: InfoRecord discovery (15 December 2026)
Check 1, info record key: 35 total, 35 distinct, 35 non-null. Pass.
Check 2, plant coverage: 35 with plant, 0 without. Pass.
Check 3, plant referential integrity: no failing rows. Control: 35 links matched a Plant node. Pass.
