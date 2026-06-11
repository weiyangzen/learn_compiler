# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_TSTBR14.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_TSTBR14.s`
Purpose: checks `tbnz` branch relocation encoding on AArch64. `_main` branches back to `foo`, and the final word is checked directly. Integration role: specialized test for 14-bit test-and-branch relocation handling. Risk: only one specific encoding form.
