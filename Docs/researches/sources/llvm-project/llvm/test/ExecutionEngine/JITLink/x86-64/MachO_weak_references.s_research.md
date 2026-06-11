# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_references.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_references.s`
Purpose: tests weak-reference GOT semantics with and without a definition of `bar`. `_main` does `cmpq $0, bar@GOTPCREL(%rip)` and `.weak_reference bar`; checks require GOT entry contents to be `bar` when present or `0` when absent. Integration role: unresolved-weak handling on Mach-O. Study note: this is a precise symbol-absence semantic test.
