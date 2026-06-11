# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqrshrn-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqrshrn-diagnostics.s`
Purpose: negative validation for unsigned rounding shift-right narrow `uqrshrn`. Symbols/config: same tuple/width checks as sibling narrowing files plus immediate range `[1,16]`. Deps/integration: tests immediate validation on unsigned narrow-shift opcode. Risks/study: should remain synchronized with `sqrshrn-diagnostics.s` and `sqrshrun-diagnostics.s`.
