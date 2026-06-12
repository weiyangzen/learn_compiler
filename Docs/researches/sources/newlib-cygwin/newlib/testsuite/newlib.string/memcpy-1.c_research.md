# Research: sources/newlib-cygwin/newlib/testsuite/newlib.string/memcpy-1.c

## Purpose
This ARM-derived test stresses `memcpy` return values and byte-copy correctness across small block sizes and source/destination alignments. It also tries to verify that bytes outside the destination range and the source buffer remain unchanged.

## Important APIs/Data Structures
Configurable macros define the sweep: `BUFF_SIZE`, `START_COPY`, `MAX_BLOCK_SIZE`, `MAX_OFFSET`, and `TOO_MANY_ERRORS`. Global `errors` and `print_error` limit diagnostics. `main` uses `src`, `dest`, and `backup_src` arrays.

## Control Flow
`main` seeds deterministic random data into `src`, copies it into `backup_src`, then loops over source alignment, destination alignment, and copy length. Each iteration clears `dest`, calls `memcpy(dest + START_COPY + da, src + sa, n)`, checks the returned pointer, checks destination bytes before/in/after the copy window, then attempts to check that `src` was unchanged. Any errors lead to `abort` after the sweep.

## Dependencies
The test depends on `<string.h>`, `<stdlib.h>`, `<stdio.h>`, `<stdarg.h>`, `rand`, and `memcpy`. Compile-time bounds checks reject configurations that would overrun the local buffers.

## Integration Points
It is a standalone testsuite executable and is useful for optimized `memcpy` implementations that vary behavior by alignment and size.

## Risks
The source-preservation loop uses `src[i]` and `backup_src[i]` while iterating with `j`, so it does not actually check every source byte and may read the stale `i` value from the previous loop. The test also intentionally avoids zero-length copies because `n` starts at 1.

## Test/Build Signals
Passing execution prints progress dots and exits zero. Failures print up to ten detailed diagnostics, then abort.
