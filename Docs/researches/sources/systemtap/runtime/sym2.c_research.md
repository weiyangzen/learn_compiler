# Research: sources/systemtap/runtime/sym2.c

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/sym2.c`
- Purpose: DWARF v5 filename lookup body split out from `sym.c` because it requires `struct context` to be known later in code generation.
- Important symbols/config:
  - `_stp_filename_lookup_5(...)`: parses `.debug_line` v5 directory and file tables using `DW_FORM_line_strp`, `DW_FORM_udata`, and optional `DW_FORM_data16` md5 fields.
  - Uses `c->dw_data.{dir_enc,file_enc,src_dir,src_file}` scratch storage and `STP_MAX_DW_SOURCES` bounds.
- Dependencies:
  - Compiled only when both `_STP_SYM_C_` and `STP_NEED_LINE_DATA` are defined.
  - Consumes `_stp_module.debug_line_str` / `debug_line_str_len` from [`sym.h`](sources/systemtap/runtime/sym.h) and `read_pointer()` infrastructure from [`sym.c`](sources/systemtap/runtime/sym.c).
- Integration role: complements `_stp_linenumber_lookup()` in `sym.c` for DWARF 5 line tables.
- Risks:
  - Implementation only handles a narrow set of DWARF forms; unknown forms are treated as BUGs and abort parsing.
  - It mutates caller-provided `context` scratch state, so reentrancy assumptions matter.
- Study notes: useful only in the DWARF v5 path; older DWARF filename logic remains in `sym.c`.
