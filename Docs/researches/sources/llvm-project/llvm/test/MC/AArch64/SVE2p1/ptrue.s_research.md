# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ptrue.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ptrue.s`
Purpose: positive encoding coverage for `ptrue pnN.<t>`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers `.b/.h/.s/.d` and several `pn8..pn15` values. Deps/integration: tests encoding tables and disassembler rendering for predicate-as-counter registers. Risks/study: a good opcode reference for `PN` register numbering across widths.
