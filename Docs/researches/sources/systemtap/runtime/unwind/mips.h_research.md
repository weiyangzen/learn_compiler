# Research: sources/systemtap/runtime/unwind/mips.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/unwind/mips.h`
- Purpose: MIPS-specific register mapping for the generic unwinder.
- Important symbols: `UNW_PC` from `cp0_epc`, `UNW_SP` from `regs[29]`, wide `UNW_REGISTER_INFO`, and default `arch_unw_init_frame_info()`.
- Dependencies/config: relies on MIPS `pt_regs`.
- Integration role: architecture adapter for DWARF unwind state.
- Risks/study notes: header guard name is incorrectly ARM-branded, suggesting copy/paste history; `sanitize` is ignored.
