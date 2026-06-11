# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/umaxqv.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/umaxqv.s`
Purpose: positive encoding coverage for `umaxqv` over `.b/.h/.s/.d`. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; destination is `vN`, predicate `p0..p7`, source `zN`. Deps/integration: encoding and round-trip coverage for unsigned max reduction. Risks/study: compare middle opcode byte with `smaxqv.s` for signedness changes.
