# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/eor.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eor.s`
Positive coverage for `eor` immediate, unpredicated vector, predicated vector, and predicate-result forms; it also checks aliasing to `not` when predicate operands match. This file is central for SVE boolean-operation coverage because it exercises multiple instruction classes sharing the `eor` mnemonic.
