# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1h-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1h-diagnostics.s`
Purpose: negative coverage for `st1h` multi-vector halfword stores. Symbols/config: validates vector-list structure, `pn8..pn15` usage, and `mul vl` index constraints; register-offset examples use `lsl #3` in invalid cases to provoke operand rejection. Deps/integration: MC matcher regression for halfword structured stores. Risks/study: complements `st1h.s`, where valid forms use `lsl #1`.
