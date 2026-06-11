# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrun-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrun-diagnostics.s`
Purpose: negative validation for signed-to-unsigned rounding shift-right narrow `sqrshrun`. Symbols/config: same tuple/width/immediate checks as `sqrshrn-diagnostics`. Deps/integration: confirms shared narrowing-immediate logic across signedness variants. Risks/study: useful paired file when changing immediate validation code.
