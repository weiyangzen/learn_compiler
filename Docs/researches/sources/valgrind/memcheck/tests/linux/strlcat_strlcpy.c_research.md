# Research: sources/valgrind/memcheck/tests/linux/strlcat_strlcpy.c

## Purpose
Checks Valgrind's intercepted `strlcpy` and `strlcat` behavior for normal and overlapping buffer cases, including deliberate one-byte overrun scenarios.

## Important APIs/data structures
Uses heap-allocated character buffer, `strlcpy`, `strlcat`, `strcat`, `sprintf`, `strcmp`, and assertions.

## Control flow
The test copies and concatenates strings normally, resets the buffer between cases, then tries source/destination overlap patterns where the source starts inside the destination, the destination starts inside the source, and sizes are deliberately wrong.

## Dependencies
Requires libc or compatibility support for `strlcpy`/`strlcat`; these functions are not ISO C and may be platform-provided or supplied by the test harness.

## Integration points
Integrates with Memcheck's replacement/wrapper logic for bounded string functions and overlap/extent checking.

## Risks
Behavior for overlapping `strlcpy`/`strlcat` is not portable C API behavior; the test is about Valgrind diagnostics rather than defining safe usage.

## Test/build signals
The normal paths use assertions for expected strings. The intentionally wrong size cases should produce Memcheck invalid read/write diagnostics.
