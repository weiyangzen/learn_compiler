# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_ehframe_canonical_symbol_comparison.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_ehframe_canonical_symbol_comparison.s`
Purpose: regression test that EH-frame PC-begin candidate sorting prefers the text symbol `_main` over common symbol `_X` when both are at address zero. Successful linking avoids an assert. Integration role: canonical symbol selection during FDE edge fixing. Risk: no explicit `FileCheck`; it is guarding against a crash/assert.
