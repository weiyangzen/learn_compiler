# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtun.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtun.s`
Purpose: positive encoding coverage for `sqcvtun`. Symbols/config: feature gate `+sme2` or `+sve2p1`; representative tuple encodings across register space. Deps/integration: end-to-end MC regression for this narrow-convert opcode. Risks/study: compare middle encoding byte against `sqcvtn.s` to see signedness-specific opcode selection.
