# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-mul-div-instructions.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-mul-div-instructions.s`
Purpose: covers multiply/divide-related vector instructions: integer `mul`, FP `fmul/fdiv`, polynomial `pmul`, saturating high multiplies `sqdmulh/sqrdmulh`, and extended multiply `fmulx`. Important config is `+neon`; dependencies include FP and polynomial subfamilies but no extra feature flags in this file. Integration role is mixed arithmetic opcode coverage with several easily conflated multiply families; risk is that scalar and by-element forms are intentionally separate and not cross-checked here. Study note: `pmul` reuses the `mul` family surface syntax but sits in a distinct polynomial encoding space.
