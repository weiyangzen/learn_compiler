# Research: sources/newlib-cygwin/newlib/libc/machine/microblaze/strlen.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/microblaze/strlen.c` provides a MicroBlaze-specific implementation of the C library `strlen` routine. It computes string length with size, word-at-a-time, or hardware-PCMP paths.

## Important APIs and Data Structures

The exported API is `strlen` with the standard `<string.h>` signature. Important local data structures are pointer variables and alignment/null-byte detection macros such as `UNALIGNED` and `DETECTNULL`; the hardware path uses MicroBlaze registers and endian-neutral load/store macros when `HAVE_HW_PCMP` is enabled.

## Control Flow

The size path increments until NUL. The C fast path uses an aligned `unsigned long *` scan and `DETECTNULL` to find the word containing the terminator, then counts exact bytes. The hardware path aligns the argument, scans words using `pcmpbf`, then advances bytewise inside the final word and returns the byte index.

## Dependencies

It depends on `<_ansi.h>`, `<string.h>`, `<limits.h>`, `LONG_MAX`, optional size optimization macros, optional `HAVE_HW_PCMP`, and `mb_endian.h`.

## Integration Points

The routine is linked by the MicroBlaze libc machine build as the target implementation of `strlen`. It must preserve the standard libc semantics while exploiting MicroBlaze alignment and optional pattern-compare instructions.

## Risks

The optimized path reads whole words once aligned, so tests should include strings at page or allocation boundaries where speculative word access could be exposed on stricter systems.

## Test and Build Signals

Build signals include compiling both size-optimized and speed-optimized variants, plus hardware-PCMP builds when enabled. Runtime tests should compare `strlen` against generic libc behavior for empty strings, aligned and unaligned addresses, early NUL bytes, and boundary-length inputs.
