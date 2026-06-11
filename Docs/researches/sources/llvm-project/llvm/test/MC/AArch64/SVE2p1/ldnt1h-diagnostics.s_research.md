# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1h-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1h-diagnostics.s`
Purpose: negative assembler coverage for `ldnt1h` halfword non-temporal loads. Symbols/config: single `RUN` uses `llvm-mc` with `-mattr=+sve2p1`; checks reject bad vector-list arity/alignment, bad `pn` range or predication form, and out-of-range `mul vl` immediates. Deps/integration: `FileCheck` validates parser/diagnostic text for the AArch64 SVE2.1 MC frontend. Risks/study: these tests pin exact wording, so harmless diagnostic text changes can fail the suite.
