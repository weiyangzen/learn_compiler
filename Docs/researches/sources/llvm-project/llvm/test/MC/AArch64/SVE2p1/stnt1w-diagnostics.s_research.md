# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1w-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1w-diagnostics.s`
Purpose: negative coverage for non-temporal word stores `stnt1w`. Symbols/config: validates malformed vector lists, bad `pn8..pn15` usage, and immediate multiple/range constraints. Deps/integration: structured NT store operand validation for `.s` elements. Risks/study: same rule set as `st1w-diagnostics.s`, so shared helper changes should update both.
