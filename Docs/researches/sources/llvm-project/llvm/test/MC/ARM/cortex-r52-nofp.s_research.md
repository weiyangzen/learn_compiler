# Research: sources/llvm-project/llvm/test/MC/ARM/cortex-r52-nofp.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cortex-r52-nofp.s`
- Purpose: confirms Cortex-R52 with `+nosimd+nofp.dp` still accepts a scalar VFP instruction.
- Important symbols/config: same `vadd.f32 s0, s1, s2` assembled once with explicit no-SIMD/no-double-precision flags and once with defaults; checks no `VPF2` error appears.
- Dependencies/integration: tests CPU/feature-model composition rather than encoding variety.
- Risks/study notes: the key nuance is that `nofp.dp` does not eliminate all FP support; this guards against overly aggressive feature disabling.
