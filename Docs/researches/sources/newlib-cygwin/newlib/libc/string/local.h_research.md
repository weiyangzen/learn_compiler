# Research: sources/newlib-cygwin/newlib/libc/string/local.h

## Purpose
Collects private string implementation helpers for alignment-aware word loops and wide-character width integration.

## Important APIs/Data Structures
`__wcwidth(wint_t)`, `__inhibit_loop_to_libcall`, `UNALIGNED_X`, `UNALIGNED_X_Y`, `LITTLE_BLOCK_SIZE`, `BIG_BLOCK_SIZE`, `TOO_SMALL_*`, `DETECT_NULL`, and `DETECT_CHAR` are shared implementation hooks.

## Control Flow
The header chooses alignment behavior based on hardware misalignment support, defines block thresholds from `sizeof(long)`, and selects 32-bit or 64-bit zero-byte detection constants from `LONG_MAX`.

## Dependencies
Includes `<_ansi.h>` and `../ctype/local.h`; relies on `LONG_MAX`, `wint_t`, and compiler support for the optional optimize attribute.

## Integration Points
Used by optimized `mem*`, `str*`, raw memory search, and `wcswidth` code paths to keep low-level assumptions consistent.

## Risks
The macros cast pointers through `long`, assume only 32-bit or 64-bit long, and can affect correctness or performance on unusual ABIs.

## Test/Build Signals
Builds exercise preprocessor selection; runtime signals include aligned/unaligned memory tests, 32/64-bit targets, and size-optimized builds.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/local.h` from work item `group_006663`. The source has 61 line(s); extracted symbols: `__wcwidth`.
