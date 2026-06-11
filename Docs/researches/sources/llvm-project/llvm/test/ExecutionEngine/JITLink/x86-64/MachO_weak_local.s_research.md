# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_local.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_local.s`
Purpose: verifies that a weak local definition is accepted and linkable. `_foo_weak` is `weak_definition` but not global; `_main` jumps to it, and graph output should show weak/local/live linkage. Integration role: local weak-symbol modeling. Risk: only display/acceptance, not coalescing behavior.
