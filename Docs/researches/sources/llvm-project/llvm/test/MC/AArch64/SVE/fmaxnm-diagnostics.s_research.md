# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnm-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnm-diagnostics.s`
- Diagnostic companion for `fmaxnm`, mirroring `fmax-diagnostics.s`.
- Rejects any immediate other than `0.0` or `1.0`, plus tied-operand, width, and predicate violations.
- Risk is accidental divergence from `fmax` rules; this file locks down parity for the non-NaN-propagating variant.
