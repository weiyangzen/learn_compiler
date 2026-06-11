# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtn.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtn.s`
Purpose: positive encoding test for `sqcvtn z?.h, {z?.s-z?.s}`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers low, middle, and top register tuples. Deps/integration: validates opcode bytes, decode, and unknown fallback. Risks/study: compact example of tuple-register encoding in narrow-convert instructions.
