# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxv-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxv-diagnostics.s`
- Diagnostic test for `fmaxv`, parallel to `fmaxnmv-diagnostics.s`.
- Rejects byte-result form, malformed predicates with suffixes or out-of-range indices, non-FP result registers, and use after `movprfx`.
- Risk is parser confusion between predicate-as-mask and predicate-as-selector syntax; this file keeps that strict.
