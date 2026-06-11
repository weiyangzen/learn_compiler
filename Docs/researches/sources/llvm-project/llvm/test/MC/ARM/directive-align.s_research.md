# Research: sources/llvm-project/llvm/test/MC/ARM/directive-align.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-align.s`
Purpose: checks ARM `.align` canonicalization to `.p2align 2` in `.data`. Important symbols are `unaligned`, `aligned`, and `trailer`, showing default and explicit `.align 2`; integration is directive parsing/pretty-printing rather than object layout; risk is that it does not inspect emitted bytes, only normalized assembly output.
