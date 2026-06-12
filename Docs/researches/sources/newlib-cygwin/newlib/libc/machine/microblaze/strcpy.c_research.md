# Research: sources/newlib-cygwin/newlib/libc/machine/microblaze/strcpy.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/microblaze/strcpy.c` provides a MicroBlaze-specific implementation of the C library `strcpy` routine. It copies a NUL-terminated source string to a destination with optional word-at-a-time and hardware-PCMP acceleration.

## Important APIs and Data Structures

The exported API is `strcpy` with the standard `<string.h>` signature. Important local data structures are pointer variables and alignment/null-byte detection macros such as `UNALIGNED` and `DETECTNULL`; the hardware path uses MicroBlaze registers and endian-neutral load/store macros when `HAVE_HW_PCMP` is enabled.

## Control Flow

The size path copies bytes until the terminating NUL. The fast C path copies aligned long words while `DETECTNULL` shows no terminator, then copies the tail bytewise. The hardware path aligns matching source/destination offsets, uses endian-neutral word load/store plus `pcmpbf`, and falls back to byte copies for unaligned prefixes and the terminating word.

## Dependencies

It depends on `<string.h>`, `<limits.h>`, optional `HAVE_HW_PCMP`, optional size optimization macros, and `mb_endian.h` for inline assembly load/store strings.

## Integration Points

The routine is linked by the MicroBlaze libc machine build as the target implementation of `strcpy`. It must preserve the standard libc semantics while exploiting MicroBlaze alignment and optional pattern-compare instructions.

## Risks

Like all `strcpy` implementations, overlap is undefined. The optimized paths also assume that aligned word reads before the first NUL are safe for the object layout used by callers.

## Test and Build Signals

Build signals include compiling both size-optimized and speed-optimized variants, plus hardware-PCMP builds when enabled. Runtime tests should compare `strcpy` against generic libc behavior for empty strings, aligned and unaligned addresses, early NUL bytes, and boundary-length inputs.
