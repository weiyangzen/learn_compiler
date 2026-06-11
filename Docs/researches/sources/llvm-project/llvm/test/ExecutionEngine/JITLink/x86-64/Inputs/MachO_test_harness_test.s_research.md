# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_test_harness_test.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_test_harness_test.s`
Purpose: harness fixture exposing public/private callable symbols, interposable symbols, a used weak def, and intentionally unresolved externals in dead code. Integration role: loaded under `-harness` to test symbol visibility, interposition, and that unused unresolved externals do not block linking. Study note: it also exports pointers to the interposed symbols so the harness can compare observed addresses.
