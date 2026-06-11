# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/match-table-replacerreg.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/match-table-replacerreg.td`
Purpose: end-to-end emission test for `GIReplaceReg`, both replacing a matched root def and replacing a temp defined by the root. Important rules are `ReplaceMatched` and `ReplaceTemp`. Role: checks matcher actions like `GIM_CheckCanReplaceReg`, `GIR_ReplaceReg`, `GIR_ReplaceRegWithTempReg`, and surrounding temp-reg creation. Risk/study note: register replacement legality is encoded in the table, not deferred entirely to runtime.
