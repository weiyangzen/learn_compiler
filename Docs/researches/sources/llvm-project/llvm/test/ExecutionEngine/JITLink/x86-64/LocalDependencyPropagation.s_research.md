# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/LocalDependencyPropagation.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/LocalDependencyPropagation.s`
Purpose: ORC debug-log test for dependency simplification. `_baz` jumps to local `_bar`, which jumps to `_foo`, which jumps to external `_external_func`; checks ensure dependencies collapse to the external only after simplification. Integration role: validates local dependency elimination in ORC emission logic. Risk: purely diagnostic, but important for correct materialization ordering.
