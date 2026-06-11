# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uadalp.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uadalp.s`
Purpose: positive coverage for predicated `uadalp` on `.b->.h`, `.h->.s`, `.s->.d`, plus compatible `movprfx` cases. Study note: unlike simple predicated arithmetic, this mnemonic’s movprfx rule is sensitive to source-vs-destination element size.
