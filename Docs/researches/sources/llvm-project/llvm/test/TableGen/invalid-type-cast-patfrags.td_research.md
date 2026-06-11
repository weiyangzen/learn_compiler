# Research: sources/llvm-project/llvm/test/TableGen/invalid-type-cast-patfrags.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/invalid-type-cast-patfrags.td`
Negative DAG-isel test for malformed pattern type-cast DAGs. The `ERROR1`..`ERROR4` cases validate arity checks, empty type-cast lists, multi-operand casts, and illegal names on type-cast nodes; dependencies include `GlobalISelEmitterCommon.td`. It protects matcher parsing for typed pattern fragments.
