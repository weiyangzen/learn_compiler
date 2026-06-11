# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-by-elem-mla.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-by-elem-mla.s`
Purpose: tests scalar fused multiply-add/subtract by selected vector element: `fmla` and `fmls` using `vN.<type>[lane]`. Important config is `+neon,+fullfp16`; key symbols are lane-index coverage across `h/s/d` element classes. Integration role is parser/encoder coverage for the scalar-by-element addressing mode, which is distinct from plain scalar and vector forms; risk is no negative lane-range tests here. Study note: lane indices encode into the instruction, so this file is useful for studying lane-bit placement.
