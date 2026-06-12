# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strlen-stub.c

## Purpose
Supplies the ARM `strlen` implementation for configurations not handled by the assembly selector, using either the generic C implementation or an inline-assembly word scanner.

## Important APIs/Data Structures
Exports or includes `strlen(const char *)`. Important data in the inline assembly include `len` in `r0`, aligned address in `r1`, loaded word in `r3`, and the `0x01010101` zero-byte detector in `ip`.

## Control Flow
Preprocessor branches select generic `../../string/strlen.c` for size or unsupported Thumb cases. Otherwise a naked function aligns the address, masks bytes before the start, scans words with `(data - 0x01010101) & ~data & 0x80808080`, and computes the byte offset using either `clz`/`rbit` or byte tests.

## Dependencies
Depends on `arm_asm.h`, `_ansi.h`, `<string.h>`, `<limits.h>`, architecture macros, and compiler support for naked functions and inline assembly. It shares selection responsibility with `strlen.S`.

## Integration Points
Integrated as the fallback companion to `strlen.S`, ensuring the ARM machine directory still provides `strlen` when no dedicated assembly include is active.

## Risks
The naked inline assembly has no compiler-generated prologue, so register and return discipline must be exact. Alignment masking, endian-specific byte counting, and architecture-specific `clz`/`rbit` guards are the main correctness risks.

## Test/Build Signals
Build signals include compiling the generic-include and inline-assembly branches. Tests should compare to generic `strlen` across alignments, short strings, long strings, and targets without CLZ support.
