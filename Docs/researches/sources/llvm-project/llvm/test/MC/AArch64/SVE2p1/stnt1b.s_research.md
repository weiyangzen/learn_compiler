# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1b.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1b.s`
Purpose: positive encoding coverage for `stnt1b`. Symbols/config: feature gate `+sme2` or `+sve2p1`; covers 2-/4-vector lists, register-offset, base-only, and `mul vl` forms. Deps/integration: encode/decode/unknown checks for NT byte stores. Risks/study: compare against `st1b.s` to isolate opcode-bit changes due to non-temporal semantics.
