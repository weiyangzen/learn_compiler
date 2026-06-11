# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-personality.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-personality.s`
Purpose: positive test for explicit `.personality __gxx_personality_v0`, with and without explicit `.handlerdata`, generating `.ARM.extab` and `.ARM.exidx` relocations. Important symbols are `func1` and `func2`; integration is personality relocation placement and default unwind opcode flushing; risk is exact section/relocation layout dependence.
