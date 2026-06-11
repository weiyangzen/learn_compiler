# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqcvtn.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqcvtn.s`
Purpose: positive encoding coverage for `uqcvtn`. Symbols/config: feature gate `+sme2` or `+sve2p1`; representative tuples across register space. Deps/integration: end-to-end MC regression. Risks/study: compare against `sqcvtn.s` for unsigned-vs-signed opcode selection.
