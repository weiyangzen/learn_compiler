# Research: sources/llvm-project/llvm/test/MC/ARM/armv8a-fpmul-error.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8a-fpmul-error.s`
Purpose: negative test for FP16 FML indexed forms and register/lane constraints. Important symbols/config: `vfmal.f16`/`vfmsl.f16`, out-of-range lane indices, negative indices, illegal high scalar/vector source registers, and matcher multi-note diagnostics; integration role: operand validation for fp16fml NEON instructions; study note: the file shows two distinct accepted shapes, `D,S,S[lane]` and `Q,D,D[lane]`, by invalid counterexamples.
