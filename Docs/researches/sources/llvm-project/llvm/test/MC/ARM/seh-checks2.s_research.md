# Research: sources/llvm-project/llvm/test/MC/ARM/seh-checks2.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/seh-checks2.s`
Negative SEH state-machine test for missing `.seh_startepilogue`, missing `.seh_endprologue`, and unterminated epilogues. Each function is constructed to trigger a specific control-flow error in unwind annotation sequencing. It is useful for understanding the assembler’s internal SEH prologue/epilogue state tracking.
