# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_xsec_branch.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_xsec_branch.s`
Purpose: cross-section branch/stub test. `_main` in `.text.main` branches to `_label1` in `.text.label1`; expected encoding is to a stub in `.text.main`, not directly back, because final section layout is not assumed during stub generation. Integration role: conservative stub creation across sections. Study note: this captures a linker-design choice, not ISA necessity.
