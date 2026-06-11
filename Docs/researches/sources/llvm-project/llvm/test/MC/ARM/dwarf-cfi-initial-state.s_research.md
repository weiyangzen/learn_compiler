# Research: sources/llvm-project/llvm/test/MC/ARM/dwarf-cfi-initial-state.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/dwarf-cfi-initial-state.s`
Purpose: checks `.cfi_startproc/.cfi_endproc` with `.cfi_sections .debug_frame` produce a CIE with the expected initial CFA state and padding nops. Important symbol is `_proc`; integration is DWARF CFI emitter correctness for ARM MC; risk is minimal code coverage but useful for frame-initial-state sanity.
