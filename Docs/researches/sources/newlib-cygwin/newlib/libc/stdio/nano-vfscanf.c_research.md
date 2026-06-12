# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-vfscanf.c

## Purpose
Implements the compact nano `vfscanf` engine and related stream/string scanning entry points.

## Important APIs/Data Structures
Key APIs include `VFSCANF`, `__SVFSCANF`, `_VFSCANF_R`, `_sungetc_r`, `__ssrefill_r`, `__SVFSCANF_R`, `vfiscanf`, `_vfiscanf_r`, `__svfiscanf_r`, and `__ssvfiscanf_r`. Shared state is `struct _scan_data_t`.

## Control Flow
The scanner locks input, iterates the format string, consumes whitespace and literals, parses width/suppression/length/conversion, sets the conversion class, then dispatches to `_scanf_chars`, `_scanf_i`, or weak `_scanf_float`. It tracks bytes read and assignments, using callback pointers for refill and pushback so stream and string sources share logic.

## Dependencies
Depends on ctype/wctype, stdio internals, `local.h`, `nano-vfscanf_local.h`, `__sccl`, `__submore`, and string refill/ungetc helpers under `STRING_ONLY`.

## Integration Points
This is the nano scan core used by scanf/fscanf/sscanf-style wrappers and integer-only aliases. It connects public wrappers to type-specific scanning helpers.

## Risks
Return values must distinguish input failure from match failure and preserve the count of completed assignments. Pushback/refill behavior is fragile at EOF and with string-only input. Weak float support must not break integer-only builds.

## Test/Build Signals
Runtime signals include scanf/sscanf behavior for whitespace, literals, `%c`, `%s`, `%[]`, integer conversions, suppressed assignments, EOF, and optional float conversions.
