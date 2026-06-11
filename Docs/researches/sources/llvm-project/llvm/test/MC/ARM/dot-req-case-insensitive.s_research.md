# Research: sources/llvm-project/llvm/test/MC/ARM/dot-req-case-insensitive.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/dot-req-case-insensitive.s`
Purpose: checks `.req/.unreq` aliases are case-insensitive in use and removal. Important symbols are alias `OBJECT` bound to `r2` then `r5`; integration is symbol-alias table lookup with case folding; risk is narrow but directly documents alias semantics.
