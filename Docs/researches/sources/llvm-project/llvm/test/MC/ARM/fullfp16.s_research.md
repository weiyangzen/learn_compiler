# Research: sources/llvm-project/llvm/test/MC/ARM/fullfp16.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16.s`
Purpose: primary positive coverage for scalar FullFP16 instruction encodings in ARM, Thumb2, and Thumb v8.1-M forms. Important configuration is `+fullfp16` across several triples; instruction families include scalar arithmetic, conversions, `vsel*`, `vmaxnm`/`vminnm`, rounding, fused ops, `vmovx`/`vins`, FP16 loads/stores, and register moves. Integration role is the main acceptance/encoding matrix for scalar FP16; study note: the duplicate spellings `vrint*.f16` and `vrint*.f16.f16` intentionally prove alias normalization.
