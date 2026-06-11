# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtb.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtb.s`
Positive encode/decode coverage for `sxtb` at destination widths `.h/.s/.d`, predicated with `/m`, plus legal `movprfx` pairings. It anchors MC behavior for predicated sign extension and shows that the destination and source share the same nominal element suffix in assembly despite representing a widening semantic.
