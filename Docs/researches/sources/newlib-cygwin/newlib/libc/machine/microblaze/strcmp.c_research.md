# Research: sources/newlib-cygwin/newlib/libc/machine/microblaze/strcmp.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/microblaze/strcmp.c` provides a MicroBlaze-specific implementation of the C library `strcmp` routine. It compares strings with a size-oriented byte loop, a word-at-a-time C path, or a MicroBlaze hardware pattern-compare path.

## Important APIs and Data Structures

The exported API is `strcmp` with the standard `<string.h>` signature. Important local data structures are pointer variables and alignment/null-byte detection macros such as `UNALIGNED` and `DETECTNULL`; the hardware path uses MicroBlaze registers and endian-neutral load/store macros when `HAVE_HW_PCMP` is enabled.

## Control Flow

The control flow first selects the compile-time implementation. The fast C path compares aligned words until a mismatch or embedded NUL is found, then finishes bytewise. The `HAVE_HW_PCMP` path aligns both arguments when possible, uses `pcmpbf`/word compare loops, and falls back to byte comparison for unaligned or final bytes.

## Dependencies

It depends on `<string.h>`, `<limits.h>`, `LONG_MAX` size, optional `HAVE_HW_PCMP`, optional `PREFER_SIZE_OVER_SPEED`, and `mb_endian.h` for endian-correct inline assembly.

## Integration Points

The routine is linked by the MicroBlaze libc machine build as the target implementation of `strcmp`. It must preserve the standard libc semantics while exploiting MicroBlaze alignment and optional pattern-compare instructions.

## Risks

The inline assembly returns a MicroBlaze comparison result from `cmpu`; any mismatch with the C `unsigned char` subtraction convention would affect callers that inspect the magnitude or sign.

## Test and Build Signals

Build signals include compiling both size-optimized and speed-optimized variants, plus hardware-PCMP builds when enabled. Runtime tests should compare `strcmp` against generic libc behavior for empty strings, aligned and unaligned addresses, early NUL bytes, and boundary-length inputs.
