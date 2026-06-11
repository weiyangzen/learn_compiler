# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-and-types-2.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-and-types-2.yaml`
- Purpose: companion fixture varying record order and semantic equality to test which TPI/IPI entities should or should not merge.
- Important symbols/config: shared-shape `FooBar`; shared `int (int, char**)` procedure; distinct `void (int, char**)` procedure for `foo`; distinct member ID `FooMethod2` despite matching member-function type shape; `main`, `main2`, and `foo` emitted in a different IPI order.
- Dependencies/integration: relies on the merge algorithm deduplicating equivalent type graphs while keeping name-distinct ID records separate.
- Risks/study notes: comments define expected sharing precisely; member-function type equality is intentionally decoupled from member-function ID equality.
