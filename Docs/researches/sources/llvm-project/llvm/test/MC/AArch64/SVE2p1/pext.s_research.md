# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pext.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pext.s`
Purpose: positive coverage for `pext` scalar predicate and predicate-pair forms over `.b/.h/.s/.d`. Symbols/config: feature gate `+sme2` or `+sve2p1`; encodes both `pN.<t>, pnM[idx]` and `{pN.<t>, pN+1.<t>}, pnM[idx]`. Deps/integration: verifies assembler/disassembler agreement and unknown decode when features are absent. Risks/study: wraparound pair syntax like `{p15.h, p0.h}` is accepted here and is worth noting when studying tuple encoding.
