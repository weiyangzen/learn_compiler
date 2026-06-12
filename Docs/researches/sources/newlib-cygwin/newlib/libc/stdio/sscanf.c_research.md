# Research: sources/newlib-cygwin/newlib/libc/stdio/sscanf.c

## Purpose
Implements string scanf wrappers for full and integer-only scanning.

## Important APIs/Data Structures
`sscanf`, `_sscanf_r`, `siscanf`, and `_siscanf_r`; delegates to `__ssvfscanf_r` or `__ssvfiscanf_r`.

## Control Flow
The wrapper constructs a read-only string-backed `FILE`, sets its length and pointers from `strlen`, starts a `va_list`, invokes the selected scanner, and returns assignment count or EOF.

## Dependencies
Depends on `string.h`, stdarg, `local.h`, and string-only vfscanf engines.

## Integration Points
Primary formatted input API for parsing from C strings; integer-only aliases support reduced builds.

## Risks
The input string is not copied, so stream state must never write into it. Empty strings, EOF, and pushback handling must match normal stream scanning.

## Test/Build Signals
Runtime signals include parsing strings, scansets, whitespace, EOF, suppressed assignments, and integer-only variants.
