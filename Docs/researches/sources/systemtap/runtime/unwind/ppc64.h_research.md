# Research: sources/systemtap/runtime/unwind/ppc64.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/unwind/ppc64.h`
- Purpose: ppc64-specific unwind register mapping, including custom DWARF/GCC register-number translation.
- Important symbols: `DWARF_REG_MAP()` handles multiple numbering schemes and maps unsupported registers to `9999`; `UNW_NR_REAL_REGS` excludes `nip`; `arch_unw_init_frame_info()` is simple copy/setup.
- Dependencies/config: depends on PowerPC `pt_regs`.
- Integration role: translates ppc64 unwind tables into the generic register model.
- Risks/study notes: comments admit ambiguity between `.eh_frame` and `.debug_frame` numbering; unsupported floating-point/vector/special regs are ignored.
