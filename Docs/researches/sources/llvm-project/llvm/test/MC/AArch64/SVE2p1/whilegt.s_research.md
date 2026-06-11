# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilegt.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilegt.s`
Purpose: positive encoding coverage for `whilegt`. Symbols/config: feature gate `+sme2` or `+sve2p1`; tests single-`pn` and predicate-pair outputs over all widths with `vlx2`/`vlx4`. Deps/integration: encode/decode regression for “greater than” relation generation. Risks/study: compare with `whilege.s` to pinpoint relation-select opcode bits.
