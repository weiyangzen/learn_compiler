# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilege-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilege-diagnostics.s`
Negative MC test for `whilege`. It validates operand parsing failures for mixed/illegal scalar register classes (`xzr` with `sp`/`w0`, `w0` with `x0`) and for a predicate missing an element suffix (`p15`). Depends on `llvm-mc` plus `FileCheck` under `-triple=aarch64 -mattr=+sve2`.

Integration role: locks assembler diagnostics for SVE2 `whilege` operand typing. Risk/study note: diagnostics are string-sensitive; coverage is narrow but intentionally targets register-width mismatches and predicate form validation.
