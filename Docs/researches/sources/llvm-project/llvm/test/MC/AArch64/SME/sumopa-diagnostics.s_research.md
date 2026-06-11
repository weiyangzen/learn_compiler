# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-diagnostics.s`
Negative operand test for both `sumopa` widths. It checks destination tile range by width (`za0-za3.s`, `za0-za7.d`), restricted predicates `p0-p7/m`, rejection of `/z`, and source element-width compatibility (`.b` for `.s`, `.h` for `.d`). Integration role is semantic validation for the signed outer-product accumulate instruction; risk is duplicated logic across `sumopa/sumops/umopa/umops/usmopa/usmops` families.
