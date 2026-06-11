# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w-diagnostics.s`
Purpose: negative coverage for `st1w` multi-vector word stores. Symbols/config: same vector-list and `pn8..pn15` checks as sibling files, with out-of-range `mul vl` indices and invalid `lsl #3` examples. Deps/integration: parser/type-check regression. Risks/study: matches `st1w.s`, where valid register-offset scale is `lsl #2`.
