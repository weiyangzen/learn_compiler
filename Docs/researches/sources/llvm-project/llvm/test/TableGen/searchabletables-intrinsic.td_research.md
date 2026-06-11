# Research: sources/llvm-project/llvm/test/TableGen/searchabletables-intrinsic.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/searchabletables-intrinsic.td`
Purpose: verifies searchable-table generation keyed by `Intrinsic` values, including generic and target-prefixed intrinsics. Important symbols are `Table<Intrinsic intr, int payload>`, `SearchableFields = ["Intr"]`, several intrinsic defs, and the expected ordering of the generated lookup index. Risks/study notes: integration depends on `SearchableTable.td` and intrinsic enum ordering; this test ensures table sort order matches enum semantics, not insertion order.
