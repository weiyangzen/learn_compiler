# Research: sources/lttng-ust/src/common/snprintf/fileext.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/fileext.h`
- Purpose: defines private FILE-extension storage for ungetc and wide-char state.
- Important symbols: `struct __lttng_ust_sfileext`, `_EXT`, `_UB`, `_FILEEXT_INIT`, `_FILEEXT_SETUP`.
- Dependencies/configuration: depends on `struct __lttng_ust_sbuf` and `struct wchar_io_data`.
- Integration role: lets stack-local `LTTNG_UST_LFILE` objects carry enough extension state for the custom formatter.
- Risks: macro-heavy initialization assumes callers provide valid storage lifetime.
- Study notes: used directly in `snprintf.c` when constructing a temporary string-backed file object.
