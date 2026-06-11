# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uminqv-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uminqv-diagnostics.s`
Purpose: negative coverage for unsigned min reduction `uminqv`. Symbols/config: same structural checks as `umaxqv-diagnostics` and other `*qv` files. Deps/integration: keeps diagnostic behavior uniform across reduction mnemonics. Risks/study: consistency regression file more than semantic complexity.
