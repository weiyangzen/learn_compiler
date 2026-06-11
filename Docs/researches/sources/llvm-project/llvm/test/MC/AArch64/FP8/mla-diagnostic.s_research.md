# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/mla-diagnostic.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/mla-diagnostic.s`
Purpose: negative diagnostics for FP8 fused multiply-add families `fmlalb`, `fmlalt`, and `fmlall*`. Important failures cover wrong vector widths, bad indexed source register restrictions (`v0`-`v7` for some forms), and lane ranges `[0,15]`. Dependencies/integration: `llvm-mc -mattr=fp8fma`. Risks/study notes: distinguishes narrow-accumulator MLA from wide-accumulator MLALL forms.
