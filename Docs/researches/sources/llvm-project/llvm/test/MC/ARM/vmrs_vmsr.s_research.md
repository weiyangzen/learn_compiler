# Research: sources/llvm-project/llvm/test/MC/ARM/vmrs_vmsr.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vmrs_vmsr.s`
Purpose: large feature/profile matrix for VFP system-register moves, covering `APSR_nzcv`/`fmstat`, `fpsid`, `mvfr*`, `fpscr`, `fpexc`, and register restrictions across ARMv7-A, Thumbv7-A, Thumbv7-M, ARMv8-A, and Thumbv8-M, with and without VFP. Risk: this file encodes matcher policy on both feature availability and whether `sp`/`pc` are legal in each mode.
