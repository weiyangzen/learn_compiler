# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_neg.S

## Purpose

`qp_neg.S` implements `_Qp_neg`, the assembly helper for quad negation.

## Important APIs and Data Structures

The exported symbol is `ENTRY(_Qp_neg)`/`END(_Qp_neg)`. The ABI uses `%o0` as destination pointer and `%o1` as source pointer. The quad value is handled as two doubleword loads/stores in floating registers.

## Control Flow

The routine loads the low and high halves from `a`, applies `fnegd` to the first doubleword to flip the sign bit, stores both halves to `c`, and returns via `jmpl %o7 + 8, %g0` with the second store in the delay slot.

## Dependencies

It depends on `<sysdep.h>` for `ENTRY` and `END` macros and on SPARC floating-point register and delay-slot assembly semantics.

## Integration Points

`_Qp_neg` is the runtime/compiler helper for unary negation of quad `long double` values. It bypasses the soft-fp C macro path because negation is just a sign-bit flip and raises no exceptions.

## Risks

Risks include assuming quad layout as two doublewords, source/destination overlap behavior, register clobber expectations, and preserving the payload and non-sign bits exactly.

## Test and Build Signals

Signals include successful assembly on SPARC, `_Qp_neg` symbol export, and tests for normal values, zeros, infinities, NaNs, payload preservation, and in-place negation if callers permit aliasing.
