# Research: sources/llvm-project/llvm/test/TableGen/size.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/size.td`
Purpose: validates `!size` on lists, dags, and strings. Important symbols are classes `A`, `B`, `D`, `S`, helper `op`, and records `A1/A2`, `D0..D4`, `S0..S4`; integration is core evaluator behavior across heterogeneous types. Risks/study notes: for dags, `!size` counts operands, not operator name, and the examples make that interpretation explicit.
