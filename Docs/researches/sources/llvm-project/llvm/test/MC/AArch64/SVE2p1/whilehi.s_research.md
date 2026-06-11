# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehi.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehi.s`
Purpose: positive encoding coverage for `whilehi`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers all widths, `vlx2`/`vlx4`, and both single-`pn` and predicate-pair outputs. Deps/integration: round-trip MC regression for unsigned “higher” relation generation. Risks/study: compare with `whilehs.s` and signed forms for opcode mapping.
