# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_common_symbol.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_common_symbol.s`
Purpose: debug-log test that COFF `.comm var,4,2` becomes a defined graph symbol in `(common)` with weak/default linkage semantics. `main` references `var(%rip)` to keep it relevant. Integration role: covers COFF common-symbol graphification. Risk: again mostly log-format coupling.
