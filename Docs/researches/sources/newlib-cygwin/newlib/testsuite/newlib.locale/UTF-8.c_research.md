# Research: sources/newlib-cygwin/newlib/testsuite/newlib.locale/UTF-8.c

## Purpose
This test exercises UTF-8 decoding behavior in the `C-UTF-8` locale through `mbtowc`. It covers valid boundary sequences and a broad set of malformed encodings, overlong forms, surrogate encodings, and illegal code positions.

## Important APIs/Data Structures
Static byte arrays encode test cases: `first`, `last`, `boundary`, continuation-byte groups, lonely start-byte groups, incomplete sequences, impossible bytes, overlong encodings, surrogate encodings, and illegal positions. `num_invalid(const char *s, int len)` counts invalid single-byte steps until a valid character appears. The test uses `setlocale` and `mbtowc`.

## Control Flow
`main` sets `LC_CTYPE` to `C-UTF-8`, then runs numbered sections matching UTF-8 validity categories. It prints whether each sequence decoded to a code point, was invalid, or unexpectedly found a valid character. The helper loops byte-by-byte over malformed sequences and returns either an invalid count or `-1`.

## Dependencies
It depends on `<locale.h>`, `<stdlib.h>`, `<stdio.h>`, wide-character conversion declarations, and availability of the `C-UTF-8` locale in newlib.

## Integration Points
The test belongs to `newlib.locale` and validates locale-dependent multibyte conversion behavior. It likely relies on expected-output comparison by the harness because many checks print diagnostics instead of aborting.

## Risks
The program returns 0 even for many unexpected decode results, so the surrounding harness must compare stdout to expected output for strong validation. UTF-8 standards evolved to reject five- and six-byte sequences; the static vectors encode a specific policy that must match newlib's intended behavior.

## Test/Build Signals
Failure to set `C-UTF-8` returns status 1. Otherwise, pass/fail signal is primarily the printed numbered output matching the testsuite baseline.
