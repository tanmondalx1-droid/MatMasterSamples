The date (15 December 2026).
The new node: PurchasingGroup, keyed on code, with the uniqueness constraint purchasing_group_key.
The new relationship: (PurchaseOrder)-[:BELONGS_TO]->(PurchasingGroup).
A note that purchasingGroup is still stored as a string on PurchaseOrder, so the data is held in two places.
A note that the counts doubled when the undirected pattern ()-[r]-() was used, and that all future counts use the directed pattern ()-[r]->().
The validation results: 3 groups, 40 BELONGS_TO, no rows from either validation query, and matching baseline counts.
