# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/invalid-imm.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/invalid-imm.s`
Purpose: exhaustive negative test for LASX immediate diagnostics. It covers element indices, shift counts, control bytes, signed small immediates, scaled memory offsets, splat/immediate loads, permute controls, and many narrowing/saturating instruction families, grouped by logical range class (`uimm1`…`uimm8`, `simm5`, scaled `simm8/9/10/11/12`, `simm13`). Role: this is the primary parser/semantic validation net for LASX immediate operands. Study note: it effectively documents the immediate constraints of the LASX ISA surface.
