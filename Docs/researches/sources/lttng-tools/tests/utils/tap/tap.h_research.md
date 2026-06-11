# Research: sources/lttng-tools/tests/utils/tap/tap.h

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/tap/tap.h`
Purpose: public C/C++ header for the TAP C library.

Important symbols/configuration: variadic macros `ok`, `ok1`, `pass`, `fail`, `skip_start`/`skip_end`; GCC/C99 branches for variadic macro compatibility; `TAP_PRINTF_FORMAT` handles MinGW printf annotations; declarations for planning, diagnostics, skip, TODO, timing, and exit-status functions.

Dependencies/integration: paired with `tap.c`, included by native tests. Macro expansion captures `__func__`, `__FILE__`, and `__LINE__` for richer failure diagnostics.

Risks: relies on compiler-specific variadic macro behavior and GNU format attributes; unsupported compilers hard-error.

Study notes: `skip_start`/`skip_end` are structured as a loop-friendly control macro, so call sites must follow the intended `continue` pattern.
