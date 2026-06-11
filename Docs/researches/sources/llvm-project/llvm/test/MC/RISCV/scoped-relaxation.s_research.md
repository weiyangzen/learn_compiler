# Research: sources/llvm-project/llvm/test/MC/RISCV/scoped-relaxation.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/scoped-relaxation.s`
Purpose: verifies that `.option relax` is sticky at file scope once used. Important symbols/config: `.dword function - .`, `.option push/pop`, `.option relax`, `.option norelax`, and expected `R_RISCV_ADD64`/`R_RISCV_SUB64` reloc pairs. Dependencies/integration: exercises assembler option state and relocation emission via `llvm-readobj`; risk/study note: subtle policy test around option scoping rather than instruction encoding.
