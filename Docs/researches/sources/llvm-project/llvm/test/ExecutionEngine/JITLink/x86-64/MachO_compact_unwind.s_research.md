# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_compact_unwind.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_compact_unwind.s`
Purpose: debug-log test for splitting `__LD,__compact_unwind`. `_main` has CFI-generated unwind info, and logs must show the compact unwind section split into one record pointing back to `_main`. Integration role: Mach-O unwind graphification. Risk: log-format dependence.
