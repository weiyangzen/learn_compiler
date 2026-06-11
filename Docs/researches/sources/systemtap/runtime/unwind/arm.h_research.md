# Research: sources/systemtap/runtime/unwind/arm.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/unwind/arm.h`
- Purpose: ARM-specific register mapping and frame initialization for the generic DWARF unwinder.
- Important symbols: `UNW_PC`, `UNW_SP`, `UNW_REGISTER_INFO`, `DWARF_REG_MAP`, `UNW_PC_IDX`, `UNW_SP_IDX`, and `arch_unw_init_frame_info()`.
- Dependencies/config: depends on `struct pt_regs` layout from ARM headers.
- Integration role: supplies the ARM register ABI consumed by generic unwind logic in `unwind.h`/`unwind.c`.
- Risks/study notes: unsupported DWARF register numbers map to `9999`; `sanitize` is ignored, so callers must not expect partial-register reconstruction.
