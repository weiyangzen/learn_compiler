# Research: sources/newlib-cygwin/newlib/libc/ssp/chk_fail.c

## Purpose
Implements `__chk_fail`, the common object-size check failure path helper used by fortified libc headers or compiler-emitted checks.

## Important APIs/Data Structures
`__chk_fail`, object-size argument `slen` where applicable, underlying libc routine, and `__chk_fail` for detected violations.

## Control Flow
The helper writes a fortify failure message to stderr and terminates through abort-style process shutdown.

## Dependencies
`sys/cdefs.h`, `ssp/ssp.h`, relevant string or stdio headers, and the underlying libc function after macro undefinition.

## Integration Points
Linked when `_FORTIFY_SOURCE` or SSP-aware headers lower checked calls to `__*_chk` symbols.

## Risks
The helper must match compiler/header expectations exactly. False negatives permit overflows; false positives terminate valid programs. Overlap checks are intentionally stricter for copy routines that require non-overlap.

## Test/Build Signals
Build signals include SSP source inclusion beyond EL/IX level 4 and, for stdio helpers, `HAVE_STDIO_DIR`. Tests should cover exact-fit, one-byte-over, overlap where relevant, and ordinary successful delegation.
