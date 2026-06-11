# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512ifmavl.s

Source group: `group-007177-355f50012bd9`
Grouped report: `Docs/researches/groups/group-007177-355f50012bd9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512ifmavl.s`
- Purpose: VL version of the IFMA test for `xmm`/`ymm` encodings on Zen 4.
- Configuration: same `llvm-mca` instruction-table regression structure, now with `(%rdi){1to2}` and `(%rdi){1to4}` broadcast forms.
- Important symbols: `vpmadd52huq` and `vpmadd52luq` across both VL widths with `{%k1}` and `{%k1} {z}` variants.
- Dependencies/integration role: ensures Znver4 performance metadata is consistent across AVX-512VL forms and that width changes do not silently perturb scheduling data.
- Visible performance patterns: register forms keep latency `4` / throughput `2.00`; memory and broadcast-memory forms are faster in throughput terms (`0.50`) but still latency `10` and load-resource heavy.
- Risks/study notes: XMM and YMM expectations are intentionally identical here, so this file is useful for spotting accidental width-dependent regressions in LLVM’s model.
