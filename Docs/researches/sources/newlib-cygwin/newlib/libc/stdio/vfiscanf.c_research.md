# Research: sources/newlib-cygwin/newlib/libc/stdio/vfiscanf.c

## Purpose

`vfiscanf.c` builds the integer-only `vfscanf` engine by defining `INTEGER_ONLY` and including `vfscanf.c`. It creates scanner symbols that omit floating-point conversion support.

## Important APIs and Data Structures

- `INTEGER_ONLY` selects `VFSCANF` as `vfiscanf`, `_VFSCANF_R` as `_vfiscanf_r`, and `__SVFSCANF_R` as `__svfiscanf_r`.
- The included scanner supplies conversion flags such as `LONG`, `SHORT`, `SUPPRESS`, `MALLOC`, and conversion types like `CT_INT`.
- String-only integer builds also use trimmed helper implementations from `vfscanf.c`.

## Control Flow

The file has no direct runtime code beyond the included implementation. During preprocessing, `INTEGER_ONLY` prevents `FLOATING_POINT` setup and maps the generic scanner names to integer-only symbols. At runtime, the scanner still parses the format string, skips whitespace, reads characters, handles integer/string/character conversions, and uses pushback for lookahead.

## Dependencies

The direct dependency is `vfscanf.c`. The included code depends on reentrancy, stdio internals, ctype/wctype, string functions, optional positional argument support, and `local.h`.

## Integration Points

`viscanf.c` and `vsiscanf.c` call `__svfiscanf_r` and `__ssvfiscanf_r` emitted from this macro path. It is the scanning counterpart to `vfiprintf.c`.

## Risks

Macro-including `vfscanf.c` means changes to shared scanner code must preserve all symbol aliases. Integer-only mode must not accidentally reference floating helpers such as `_strtod_r`. The string-only helper substitutions must stay compatible with the main scanner's pushback and refill expectations.

## Test and Build Signals

Build signals include successful integer-only scanner linkage without floating conversion objects. Runtime signals include correct `%d`, `%i`, `%u`, `%x`, `%o`, `%s`, `%c`, scansets, assignment suppression, width handling, and EOF/match-failure returns.
