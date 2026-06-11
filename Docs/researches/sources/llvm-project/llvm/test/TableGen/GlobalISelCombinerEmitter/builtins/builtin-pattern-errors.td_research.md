# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/builtin-pattern-errors.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/builtin-pattern-errors.td`
Purpose: negative coverage for GlobalISel combiner builtins `GIReplaceReg` and `GIEraseRoot`. The file checks parse errors, builtin placement restrictions, operand-count validation, and semantic constraints like only replacing registers defined by the root. Role: hardens builtin DSL parsing and rule validation. Risk/study note: these builtins have stricter semantics than ordinary MIR patterns.
