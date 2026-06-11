# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/add.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/add.s`
Positive test for nearly every `add` form visible here: vector-vector unpredicated, predicated tied-destination, and immediate forms for `.b/.h/.s/.d`, all accepted with `+sve` or `+sme`. Important details are alias/canonical-print behavior for shifted immediates, exact opcode differences by width, and legal movprfx sequences at the end.
