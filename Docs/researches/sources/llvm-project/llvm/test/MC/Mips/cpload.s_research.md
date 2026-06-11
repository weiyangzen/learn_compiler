# Research: sources/llvm-project/llvm/test/MC/Mips/cpload.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cpload.s`
Purpose: positive coverage for `.cpload` expansion in O32 PIC code and non-expansion in N32/N64. Important symbols/configuration: `.option pic2`, `.set noreorder`, `.cpload $25`; O32 object output must synthesize `_gp_disp` `HI16/LO16` sequence and `addu $gp,$gp,$25`, while N32/N64 explicitly must not. Integration role: protects ABI-conditional GP setup lowering; risk is emitting legacy O32 sequences for N32/N64.
