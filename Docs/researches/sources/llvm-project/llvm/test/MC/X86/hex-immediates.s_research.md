# Research: sources/llvm-project/llvm/test/MC/X86/hex-immediates.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/hex-immediates.s`
Purpose: objdump-formatting test for `--print-imm-hex`. Important symbols/config: `movabsq`, RIP-relative `leaq`, immediate `subq`, and scaled-index `leal`. Integration role: validates presentation of immediates/displacements in disassembly rather than assembly correctness; risk/study note: small but user-visible tooling behavior.
