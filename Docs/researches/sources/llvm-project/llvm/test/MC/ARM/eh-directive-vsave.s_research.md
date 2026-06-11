# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-vsave.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-vsave.s`
Purpose: validates `.vsave` encoding for low (`d0+`) and high (`d16+`) contiguous VFP register ranges via EHABI `0xC9` and `0xC8` forms. Important symbols are `func1a-d` and `func2a-c`; integration is unwind opcode selection for VFP register saves; risk is exact-byte brittleness, but it is the main `.vsave` reference.
