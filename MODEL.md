## Step 3: InfoRecord (in progress, paused 15 December 2026)

### Status
- Discovery checks 1 to 3 passed (see below).
- Step 3a (InfoRecord constraint): not yet run.
- Step 3b (InfoRecord nodes and links): not yet run.
- Database is unchanged since Step 2.

### Discovery results
- Check 1, info record key: 35 total, 35 distinct, 35 non-null. Pass.
- Check 2, plant coverage: 35 with plant, 0 without. Pass.
- Check 3, plant referential integrity: no failing rows. Control: 35 links matched a Plant node. Pass.
  - The first version used `r.werks`, which is not a property on SUPPLIES. It tested nothing and is superseded.

### Decisions

**Decision 1: InfoRecord key (final)**
- Key is `infoRecord` alone.
- Reason: one supplier-material pair can have several agreements, one per purchasing organisation.
- Sample data has one record per pair, so the multi-record case is untested.

**Decision 2: SUPPLIES as a derived shortcut (final)**
- SUPPLIES is kept alongside InfoRecord during Step 3, then becomes derived.
- Meaning: one SUPPLIES link per supplier-material pair that has at least one InfoRecord. A pair with two InfoRecords (for example P01 and P02) has one SUPPLIES link, never two.
- Rebuild rule (Rule B): delete all derived SUPPLIES links, then recreate one per pair that has at least one InfoRecord.
- Rebuild means: wipe the graph and reload from the CSVs, then derive SUPPLIES. A plain MERGE reload does not remove InfoRecords that were dropped from the source.
- Rejected: deleting links per removed record (Rule A). It would lose a link while another agreement still covers the pair.
- Sample data has one InfoRecord per pair, so the multi-record case is untested until a second record is added to the CSV.

**Decision 3: plant rule for plant questions (final)**
- Inclusive: a plant question returns agreements linked to that plant, plus agreements with no plant.

**Decision 4: purchasingOrg (final)**
- `purchasingOrg` is a property on InfoRecord, not part of the key.
- The sample data doesn't include it yet. Add it to the CSV before testing the multi-record case.

### Relationships
- `(Supplier)-[:HAS_INFO_RECORD]->(InfoRecord)`
- `(InfoRecord)-[:FOR_MATERIAL]->(Material)`
- `(InfoRecord)-[:VALID_AT]->(Plant)`, created only where a plant is set.
- `FOR` is not reused, because it already means PurchaseOrderItem to Material.

### What is Rule-B?
- No agreement means no SUPPLIES link.
- Two agreements (P01 and P02) mean one SUPPLIES link.
 - Deleting one agreement leaves P02, so Rule B keeps the link.
 - Rule B deletes the derived links, then recreates each pair that still has at least one agreement/Purchase Info Record.

### Resume point
Step 3a.
