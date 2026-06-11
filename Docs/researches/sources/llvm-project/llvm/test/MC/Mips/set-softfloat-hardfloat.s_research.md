# Research: sources/llvm-project/llvm/test/MC/Mips/set-softfloat-hardfloat.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-softfloat-hardfloat.s`
Simple positive round-trip for `.set hardfloat` / `.set softfloat` under an initially soft-float target. It verifies the assembler honors the temporary override for FP arithmetic and then prints the directives back.
