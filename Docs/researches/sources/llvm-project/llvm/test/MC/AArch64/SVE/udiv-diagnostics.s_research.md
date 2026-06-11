# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/udiv-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udiv-diagnostics.s`
Negative test for predicated unsigned divide `udiv`, rejecting `.b/.h` widths, non-tied destination/source in predicated form, and invalid restricted predicates. It is a concise study note that SVE `udiv` only exists here for `.s` and `.d` and uses the standard tied-destination predicated arithmetic form.
