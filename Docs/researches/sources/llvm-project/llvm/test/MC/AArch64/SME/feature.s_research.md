# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/feature.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/feature.s`
Another implication test, verifying that SME-related feature flags imply streaming-compatible SVE instructions (`tbx`) and BF16 support (`bfdot`). The RUN lines cover `+sme`, `+sme-f64f64`, and `+sme-i16i64`, so the implication is shared across the SME family. Integration role is high-level feature composition regression.
