# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmlal.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmlal.s`
Positive BF16 coverage for `bfmlalb` and `bfmlalt` in vector and indexed-lane forms, including boundary lane `7` and several nontrivial register combinations. Integration role is broad opcode coverage plus confirmation that unpredicated `movprfx` can legally precede these accumulation forms.
