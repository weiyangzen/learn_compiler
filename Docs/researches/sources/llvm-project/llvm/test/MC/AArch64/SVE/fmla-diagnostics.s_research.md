# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmla-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmla-diagnostics.s`
- Negative coverage for both predicated vector `fmla` and indexed-lane `fmla` forms.
- Important constraints: restricted predicates for the predicated form, width legality, restricted lane-source Z-register ranges (`z0..z7` for `.h/.s`, `z0..z15` for `.d`), lane bounds, and special `movprfx` rule disallowing predicated `movprfx` before indexed `fmla`.
- Study note: this file exposes two assembler forms under one mnemonic, making it especially useful for understanding operand-shape dispatch.
