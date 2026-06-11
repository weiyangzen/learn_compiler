# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uminqv.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uminqv.s`
Purpose: positive encoding coverage for `uminqv`. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; covers all widths and representative register numbers. Deps/integration: encode/decode/unknown regression. Risks/study: compare with `umaxqv.s` to isolate min/max opcode-bit differences.
