# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-operand-types.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-operand-types.td`
Purpose: checks type-constrained operands in combiner match/apply patterns. The rule mixes `i8`, `i32`, and `i64`, requiring root checks, temp-register types, and operand sharing across matched instructions. Role: ensures typed operands become explicit type predicates and typed temp-register creation in emitted tables. Study note: useful for seeing how `GILLT_*` IDs are assigned in actions.
