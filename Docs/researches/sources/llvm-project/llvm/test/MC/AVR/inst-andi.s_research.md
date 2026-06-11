# Research: sources/llvm-project/llvm/test/MC/AVR/inst-andi.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-andi.s`
Purpose: tests immediate-mask encoding for `andi` on high registers and a symbolic immediate placeholder. Important symbol is `BAR`, used only to confirm assembly can carry a relocatable immediate form through object emission. Study note: disassembly prints the resolved placeholder as `0`, so the encoding-side check is the real assertion.
