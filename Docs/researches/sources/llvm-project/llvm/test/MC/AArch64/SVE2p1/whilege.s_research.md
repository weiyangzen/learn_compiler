# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilege.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilege.s`
Purpose: positive encoding coverage for `whilege` across `.b/.h/.s/.d`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers `pnN.<t>, xA, xB, vlx{2,4}` and predicate-pair result forms without explicit pattern operand. Deps/integration: encode/decode regression for compare-generated predicate counters. Risks/study: excellent reference for how single-`pn` and predicate-pair encodings differ.
