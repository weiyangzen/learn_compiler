# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-spsel-sysreg.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-spsel-sysreg.s`
- Purpose: checks valid and invalid system-register uses around `SPSel`, `DAIFSet`, and `ESR_EL1`.
- Important symbols/config: uses `not llvm-mc` so the file intentionally mixes successful encodings with later diagnostics; valid cases cover `msr` immediate, `msr` register, and `mrs`.
- Dependencies: system register tables, writable/readable classification, immediate-range validation for pstate-like operands, and diagnostic text.
- Integration role: regression test for operand-kind discrimination between pstate immediates and ordinary system registers.
- Risks: error strings are exact-match sensitive; only a few system registers are sampled.
- Study notes: `DAIFSet` accepts an immediate but is not readable; `ESR_EL1` is readable/writable as a system register but does not accept immediate form.
