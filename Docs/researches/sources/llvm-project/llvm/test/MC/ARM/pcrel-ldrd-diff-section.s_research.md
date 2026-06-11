# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-ldrd-diff-section.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-ldrd-diff-section.s`
Mixed positive/negative test for `ldrd` to symbols in another section: ARM should emit relocations, Thumb should reject with “unsupported relocation type” when `ERR` is defined. The visible purpose is to separate support between ARM `arm_pcrel_10_unscaled` and Thumb `t2_pcrel_10` handling across sections. Study note: section locality matters here; same syntax has different relocation feasibility by mode.
