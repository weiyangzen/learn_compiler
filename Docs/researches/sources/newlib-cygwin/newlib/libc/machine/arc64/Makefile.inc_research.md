# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/Makefile.inc

Purpose: Registers ARC64 machine-specific libc sources with the newlib build.

Important APIs/data structures: Appends assembly and stub files to `libc_a_SOURCES`, including memory, string, and nonlocal jump routines.

Control flow: There is no runtime control flow. Build control is a flat source list that lets individual files decide their own feature-guarded contents.

Dependencies: Depends on automake-style `%D%` substitution and the listed source files' internal preprocessor gates.

Integration points: Determines which ARC64 files participate in `libc.a`, including fallback stubs for `memcmp`, `memcpy`, and `memset`.

Risks: Missing a source here can produce unresolved libc symbols; extra spaces around `memmove.S\` are worth preserving carefully in build edits.

Test/build signals: ARC64 newlib build should compile all listed sources and link `libc.a` with the expected string/memory symbols.
