# Research: sources/newlib-cygwin/newlib/libc/stdio/siscanf.c

## Purpose
Implements integer-only string scanf wrappers.

## Important APIs/Data Structures
`siscanf` and `_siscanf_r`; delegates to `__ssvfiscanf_r`.

## Control Flow
The wrapper builds a string-backed `FILE` over the input text, starts a `va_list`, invokes the integer-only string scanner, ends the list, and returns assignment count or EOF.

## Dependencies
Depends on string length, stdarg, `local.h`, and integer-only vfscanf support.

## Integration Points
Provides sscanf-like parsing without floating scan code size.

## Risks
Input is read from immutable string memory; scanner pushback/refill must stay in string mode. Floating conversions are intentionally unsupported or reduced.

## Test/Build Signals
Runtime signals include integer parsing from strings, EOF on empty input, assignment suppression, and return counts.

Additional research note: The file mirrors `sscanf` but binds to the integer-only scanner, making it a footprint-oriented compatibility entry point. Format coverage should confirm that integer conversions work while floating conversions follow the configured integer-only behavior rather than pulling in float parsing.
