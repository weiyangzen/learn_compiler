# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rev.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rev.s`
Positive test for `rev`; it covers `.b/.h/.s/.d` encodings and legal `movprfx` compatibility examples in the positive stream. It serves as the baseline byte/disassembly coverage for the unpredicated reverse operation; risk is that the mnemonic’s legality after `movprfx` is split across this file and the diagnostics twin.
