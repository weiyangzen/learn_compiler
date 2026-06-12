# Research: sources/newlib-cygwin/newlib/libc/stdlib/std.h

## Purpose
Provides legacy helper macros and prototypes for an older decimal string-to-double implementation.

## Important APIs/Data Structures
Defines character classification macros `Ise`, `Isdigit`, `Isspace`, `Issign`, `Val`, exponent bounds `MAXE`/`MINE`, parser flags `SIGN`, `ESIGN`, `DECP`, and prototypes for `__ten_mul`, `__adjust`, and `__exp10`.

## Control Flow
No runtime control flow; it supplies parser predicates and constants to C files that include it.

## Dependencies
Includes standard headers such as `<stdlib.h>`, `<stdio.h>`, `<errno.h>`, `<limits.h>`, `<math.h>`, and conditionally `<ctype.h>`.

## Integration Points
The prototypes reference `struct _reent`, tying the helpers into Newlib's reentrant conversion support. It is separate from the newer `gdtoa` path used by `strtod.c`.

## Risks
Macros evaluate arguments directly and only handle basic ASCII forms. If reused in locale-sensitive paths, they would bypass locale rules.

## Test/Build Signals
Build signals come from consumers compiling with the prototypes and macro definitions. Tests should focus on any source that includes this header rather than this header alone.
