# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-aba-abd.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-aba-abd.s`
Purpose: checks encodings for absolute difference and absolute difference-accumulate, integer and floating-point. Key symbols are `uaba/saba/uabd/sabd` and FP `fabd` including half-precision; integration is NEON ALU encoding tables, with study value in contrasting signed/unsigned opcode lanes.
