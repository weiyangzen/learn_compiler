# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpa.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpa.s`
Positive encoding coverage for `brkpa p?.b, p?/z, p?.b, p?.b`, using both mixed and all-`p15` operands. Study note: unlike `brkn`, no tied-operand restriction is enforced in the visible tests.
