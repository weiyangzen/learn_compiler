# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_local_branch.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_local_branch.s`
Purpose: verifies a local backward branch to `_label1` encodes correctly even with weak symbol declaration. `_main` branches to `_label1`, and the final instruction word is checked. Integration role: direct local branch relocation on AArch64 ELF. Risk is narrow.
