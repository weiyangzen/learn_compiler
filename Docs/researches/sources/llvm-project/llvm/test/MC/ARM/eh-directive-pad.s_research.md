# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-pad.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-pad.s`
Purpose: validates `.pad` encoding for many positive and negative stack adjustments across opcode size ranges, including ULEB128 escape cases. Important symbols are `func1`, `func2a/b`, `func3a/b`, `func4a/b`, `func5a/b/c`; integration is unwind opcode selection based on stack delta magnitude/sign; risk is raw-byte dependence, but it is the main reference for `.pad` encoding rules.
