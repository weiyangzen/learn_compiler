# Research: sources/lttng-tools/m4/ax_add_am_macro_static.m4

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/m4/ax_add_am_macro_static.m4`
Small helper macro layering on `AX_AM_MACROS_STATIC`. It ensures the static automake include file exists, then appends a provided rule into `AMINCLUDE_STATIC` via `AX_AC_APPEND_TO_FILE`. Integration role is incremental generation of static automake macro fragments. Risk is low, but it depends on the generated include-file convention being used consistently in `Makefile.am`.
