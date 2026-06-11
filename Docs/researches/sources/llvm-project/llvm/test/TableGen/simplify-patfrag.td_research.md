# Research: sources/llvm-project/llvm/test/TableGen/simplify-patfrag.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/simplify-patfrag.td`
Purpose: checks that a `PatFrags` with multiple alternatives is simplified into working SelectionDAG patterns, and that `GISelShouldIgnore` does not suppress the DAG isel emitter. Important symbols are target `Demo`, register class `GPR`, instruction `i2f`, node `specialconvert`, and fragment `anyconvert`. Risks/study notes: matcher emission must retain both `bitconvert` and target-specific alternatives; the `IGNORE` mode protects against cross-emitter flag leakage.
