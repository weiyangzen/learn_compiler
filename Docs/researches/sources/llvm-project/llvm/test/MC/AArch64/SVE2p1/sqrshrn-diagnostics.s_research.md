# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrn-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrn-diagnostics.s`
Purpose: negative validation for signed rounding shift-right narrow `sqrshrn`. Symbols/config: checks tuple size/alignment, destination/source width relation, and immediate range `[1,16]` for `.s -> .h`. Deps/integration: exercises immediate-range checking layered on top of tuple parsing. Risks/study: immediate diagnostics are explicit and likely reused by sibling narrowing instructions.
