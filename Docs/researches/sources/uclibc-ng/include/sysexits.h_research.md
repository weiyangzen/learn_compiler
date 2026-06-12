# Research: sources/uclibc-ng/include/sysexits.h

## Purpose

`sources/uclibc-ng/include/sysexits.h` defines BSD `EX_*` process exit codes. In this subset it should be read as part of the standard exit status macros surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYSEXITS_H 1`
- `#define EX_OK 0 /* successful termination */`
- `#define EX__BASE 64 /* base value for error messages */`
- `#define EX_USAGE 64 /* command line usage error */`
- `#define EX_DATAERR 65 /* data format error */`
- `#define EX_NOINPUT 66 /* cannot open input */`
- `#define EX_NOUSER 67 /* addressee unknown */`
- `#define EX_NOHOST 68 /* host name unknown */`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYSEXITS_H`), preventing duplicate declarations in large include graphs. Most behavior is compile-time macro expansion, so caller code receives constants, type-generic dispatch, or pointer manipulation rather than callable functions.

## Dependencies

The header has no direct `#include` directives; it is macro/constant-only or relies on the including context for prerequisite names.

## Integration Points

Command-line tools use it to return structured failure categories.

## Risks

Risk is mostly compatibility: numeric values must remain stable for scripts and callers.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sysexits.h>` under the target uClibc-ng configuration.
