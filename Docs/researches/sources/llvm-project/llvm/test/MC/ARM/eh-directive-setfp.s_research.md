# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-setfp.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-setfp.s`
Purpose: validates `.setfp` unwind encoding across zero, positive, and negative frame-pointer offsets, including large-offset ULEB128 cases. Important symbols are `func1`, `func2a/b`, `func3a/b`, `func4a/b`, `func5a/b/c`; integration is frame-pointer reconstruction opcode synthesis; risk is byte brittleness, but this is the core `.setfp` study file.
