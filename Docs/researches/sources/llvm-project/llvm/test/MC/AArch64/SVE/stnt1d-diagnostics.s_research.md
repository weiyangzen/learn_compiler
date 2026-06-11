# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1d-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1d-diagnostics.s`
Negative assembler coverage for `stnt1d`, with VL offset bounds `[-8,7]`, source width restricted to `.d`, predicate validation, singleton vector-list syntax, and `movprfx` hazard checks on the `lsl #3` register-offset form. Risk is mostly exact-message brittleness, but the file clearly separates invalid element-width errors from generic operand rejection.
