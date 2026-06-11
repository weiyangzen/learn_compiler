# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-integrated-test.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-integrated-test.s`
Purpose: realistic EH directive integration test modeling C++-style prologue/epilogue patterns with and without frame-pointer elimination. Important symbols are `func1`, `func2`, `.save`, `.vsave`, `.pad`, `.setfp`, `.personality`, and `.handlerdata`; integration is end-to-end unwind opcode synthesis into extab bytes; risk is opaque expected bytes unless read with EHABI opcode rules.
