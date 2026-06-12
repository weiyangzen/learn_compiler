# Research: sources/uclibc-ng/libc/stdlib/lcong48.c

## Purpose

`sources/uclibc-ng/libc/stdlib/lcong48.c` implements part of the POSIX/SVID `*rand48` pseudo-random number family.

## Important APIs/Data Structures

Visible functions are `__lcong48_r`, `lcong48; compile-time selectors are none; aliases/visibility entries are __lcong48_r,lcong48_r. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important data structures are the 48-bit seed array`, `multiplier/addend parameters`, `and struct drand48_data` for reentrant variants.

## Control Flow

Wrapper functions prepare global or caller-supplied state, call the shared 48-bit linear congruential iteration helper, and convert the resulting state into floating-point, signed long, or nonnegative long outputs. `lcong48` updates the generator parameters.

## Dependencies

Depends on `stdlib.h`, integer limits/types, optional IEEE754 helpers for floating conversion, errno for invalid state, and the shared `__drand48_iterate` routine.

## Integration Points

Integrates with global and reentrant random APIs, preserving shared generator semantics across drand48, erand48, jrand48, and lrand48 families.

## Risks

Risks include seed/state layout compatibility, signed conversion edges, floating mantissa construction, and thread-safety differences between global and `_r` APIs.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
