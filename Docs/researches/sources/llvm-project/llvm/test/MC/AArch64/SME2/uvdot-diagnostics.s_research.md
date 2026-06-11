# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uvdot-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uvdot-diagnostics.s`
Negative parser test for SME2 `uvdot`, driven by `not llvm-mc ... -mattr=+sme2 | FileCheck`. It exercises index bounds, `w8..w11` tile selector restrictions, matrix suffix checks (`za.s` vs `za.d`/`za.b`), vector-list shape rules for `vgx2`/`vgx4`, and lane bounds for `.h`/`.b` forms. Dependency surface is the AArch64 SME2 assembler diagnostic machinery; risk is high brittleness because every `CHECK` locks exact wording and even one typo or wording cleanup in diagnostics will fail the test. Study note: this file is effectively the operand-validation spec for `uvdot` forms.
