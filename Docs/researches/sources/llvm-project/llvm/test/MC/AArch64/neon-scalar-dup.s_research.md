# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-dup.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-dup.s`
Purpose: tests scalar element extraction aliases `dup` and `mov` from vector lanes into scalar SIMD registers. Important symbols are lane-index coverage for `b/h/s/d`, and FileCheck allows either printed mnemonic via `{{dup|mov}}`, acknowledging alias normalization. Integration role is alias/parsing coverage for scalar lane moves; risk is no invalid-lane diagnostics. Study note: this is a good example of tests that intentionally tolerate multiple canonical spellings.
