# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/fmops-fp64.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmops-fp64.s`
Positive FP64 non-widening encoding coverage for `fmops` under `+sme-f64f64`, using the same operand spread as `fmopa-fp64.s`. This anchors the exact opcode differences for the FP64 matrix-op sibling. Main risk is opcode confusion with `fmopa`, since the syntax and feature gate are otherwise the same.
