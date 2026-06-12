# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strcpy-stub.c

Purpose: Provides generic C `strcpy` for ARC configurations that prioritize size or use RF16.

Important APIs/data structures: Conditionally includes `../../string/strcpy.c`; no local data structures or wrapper logic are defined.

Control flow: Preprocessor-only selection: fallback C is compiled when `__OPTIMIZE_SIZE__`, `PREFER_SIZE_OVER_SPEED`, or `__ARC_RF16__` is defined.

Dependencies: Generic newlib string implementation and ARC optimization macros.

Integration points: Complements `strcpy.S`, `strcpy-bs.S`, and `strcpy-bs-arc600.S`.

Risks: Guard mismatch with assembly files can create missing or duplicate `strcpy` symbols.

Test/build signals: Size/RF16 builds should link generic `strcpy`; regular string tests cover behavior.
