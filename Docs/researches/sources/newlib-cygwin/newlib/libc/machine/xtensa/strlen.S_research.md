# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/strlen.S

## Purpose
`strlen.S` implements the Xtensa machine version of `strlen`. It returns the number of bytes before the first NUL byte in a string and uses aligned word scanning to reduce per-byte overhead.

## Important APIs/data structures
The exported API is the global `strlen` symbol. Argument `a2` holds the input string pointer and also receives the length result before return. The implementation uses `MASK0` through `MASK3` from `xtensa-asm.h` to test each byte lane of a 32-bit word, and `leaf_entry`/`leaf_return` to abstract over windowed versus call0 return sequences.

## Control flow
The function starts with `a3 = a2 - 4` so the aligned loop can over-increment and compute the final difference uniformly. It handles odd and two-mod-four starting addresses with byte or partial-word checks, then enters the aligned word loop. The aligned loop loads one word at a time, tests byte lanes in order for zero, and branches to labels that adjust `a3` to the exact NUL-byte address. The result is computed as the terminating-byte address minus the original string pointer.

## Dependencies
The file includes `xtensa-asm.h` and therefore depends on Xtensa core configuration macros from `<xtensa/config/core-isa.h>`. Conditional assembly uses `XCHAL_HAVE_LOOPS`, `XCHAL_HAVE_DENSITY`, and endian-sensitive byte masks.

## Integration points
This symbol is the Xtensa libc implementation used by standard `<string.h>` callers. It shares mask and entry/return conventions with neighboring Xtensa assembly routines such as `strcpy.S` and `strncpy.S`, so changes to `xtensa-asm.h` affect all of them together.

## Risks
The word-scan strategy may read bytes past the terminating NUL within an aligned word, which is normal for optimized `strlen` but risky for invalid or boundary-adjacent addresses. Any mistake in byte-lane mask selection changes lengths on big-endian versus little-endian cores. Hardware-loop alignment padding is architecture-specific and can break assembly if changed casually.

## Test/build signals
Build coverage should include Xtensa cores with and without hardware loops and density instructions. Runtime tests should cover every starting alignment, NUL in each byte lane, empty strings, long aligned strings, and big-endian/little-endian configurations where available.
