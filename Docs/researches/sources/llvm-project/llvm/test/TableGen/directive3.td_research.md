# Research: sources/llvm-project/llvm/test/TableGen/directive3.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/directive3.td`
Negative directive-schema validation test. `TDL_DirA` repeats clauses across `allowedClauses`, `allowedOnceClauses`, and `requiredClauses`, and tblgen must report duplicates and a summary error. It protects directive-definition consistency before code generation.
