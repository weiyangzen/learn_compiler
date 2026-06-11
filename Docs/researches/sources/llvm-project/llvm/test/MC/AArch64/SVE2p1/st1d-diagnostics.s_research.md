# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d-diagnostics.s`
Purpose: negative coverage for `st1d` multi-vector doubleword stores. Symbols/config: same validations as `st1b-diagnostics`, but register-offset requires `lsl #3` and the list elements are `.d`. Deps/integration: parser/type checks for widest structured store form. Risks/study: good to compare immediate and scale rules against `st1h`/`st1w`.
