# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/SystemZ/cfi-relo-pc64.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/SystemZ/cfi-relo-pc64.s`
Purpose: dual-purpose SystemZ test. First it uses `llvm-readobj`/`FileCheck` to prove `.rela.eh_frame` contains `R_390_PC64` to `foo` and `R_390_PC32` to `.text`; then RuntimeDyld links it with globals to ensure those relocations are fixable. Integration role: EH-frame relocation generation plus consumer support. Risk: split between object-format validation and linker behavior.
