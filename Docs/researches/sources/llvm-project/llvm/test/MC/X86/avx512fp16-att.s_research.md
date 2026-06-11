# Research: sources/llvm-project/llvm/test/MC/X86/avx512fp16-att.s

Source group: `group-006978-d6541a5883ae`
Grouped report: `Docs/researches/groups/group-006978-d6541a5883ae_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512fp16-att.s`
- Purpose: broad AT&T-syntax MC coverage for AVX-512 FP16. The first `RUN` checks emitted encodings; the second reassembles without `--show-encoding` and asserts `CHECK-NO-WARN-NOT: warning`, making this the “legal forms should assemble cleanly” baseline.
- Important symbols/instruction families: scalar/vector moves (`vmovsh`, `vmovw`), arithmetic (`vadd*`, `vdiv*`, `vmax*`, `vmin*`, `vmul*`, `vsub*`), comparisons/classification (`vcmp*`, `vcomish`, `vucomish`, `vfpclass*`), conversion families between FP16 and integer/FP32/FP64 types, exponent/mantissa/reduction/rounding helpers (`vgetexp*`, `vgetmant*`, `vreduce*`, `vrndscale*`), reciprocal/sqrt/rsqrt/scalef, standard FMA, and complex FMA mnemonics.
- Configuration details under test: EVEX masking/zeroing, SAE/rounding decorators, broadcast counts that vary with lane width (`{1to32}`, `{1to16}`, `{1to8}`), large positive displacements and compressed-displacement edges (`8128`, `4064`, `2032`, `1016`, `508`) plus negative minima. Several alias-like spellings with `z` suffixes are also explicitly accepted and printed.
- Dependencies/integration: exercises the AT&T parser, FP16 instruction definitions, encoder, and printer. Because it forbids warnings, it complements the dedicated complex-FMA warning tests by establishing that normal FP16 coverage does not trip semantic diagnostics.
- Risks: this is a huge manually curated matrix, so maintenance cost is high and failures may be noisy when printer text or operand canonicalization changes. Coverage is wide but mostly positive-path; semantic rejection/warning behavior is intentionally not explored here.
- Study notes: use this file as the main map of AVX-512FP16 surface area in the MC layer. The displacement/broadcast patterns show how compressed displacement scales change by element width and vector length, which is useful when reading encoder tables.
