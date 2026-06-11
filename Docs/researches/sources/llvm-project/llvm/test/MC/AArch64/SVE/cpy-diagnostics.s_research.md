# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cpy-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cpy-diagnostics.s`
Large negative test for `cpy`, covering scalar-source width matching and the nontrivial immediate domains for `.b/.h/.s/.d` forms, including `lsl #8` encodable cases. This file mainly documents how `cpy` is parsed as an alias surface over SVE `mov`, so range logic is the highest-risk area.
