# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrun.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrun.s`
Purpose: positive encoding coverage for `sqrshrun`. Symbols/config: feature gate `+sme2` or `+sve2p1`; representative source tuples and immediates. Deps/integration: round-trip encode/decode regression. Risks/study: compare against `sqrshrn.s` for opcode-bit differences tied to unsigned destination semantics.
