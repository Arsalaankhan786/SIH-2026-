# Person 17 QA

- Entities: 20
- Relationships: 17
- Evidence records: 17
- Invalid relationship endpoints: 1
- Invalid evidence references: 0
- Conflict group demonstrated: CG-01
- Cross-case recurrence demonstrated: yes
- Temporal evidence demonstrated: yes
- Synthetic-data scope: explicit
- Real-world accuracy claim: none

## Jury attack handled
**Question:** What if the same phone is linked to two people?
**Answer:** TRACEFORGE does not silently choose one identity. It surfaces the conflict, preserves both source records and asks the investigator to review the evidence before merging.

**Question:** Why this person instead of the most-connected person?
**Answer:** TRACEFORGE combines network position with cross-case recurrence, temporal activity, multi-source support, evidence confidence and relationship strength.
