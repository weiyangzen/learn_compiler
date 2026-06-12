# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/qp_util.c

## Purpose

`qp_util.c` implements `__Qp_handle_exceptions`, a helper that raises floating-point exceptions for software quad operations by executing small hardware floating-point operations.

## Important APIs and Data Structures

The exported API is `void __Qp_handle_exceptions(int exceptions)`. It checks soft-fp flags such as `FP_EX_INVALID`, `FP_EX_DIVZERO`, `FP_EX_OVERFLOW`, `FP_EX_UNDERFLOW`, and `FP_EX_INEXACT`.

## Control Flow

For each requested exception, the function executes a volatile single- or double-precision SPARC floating operation that should raise the corresponding hardware status flag. Overflow and underflow clear `FP_EX_INEXACT` afterward so inexact is not raised twice.

## Dependencies

It includes `<float.h>`, `<math.h>`, `<assert.h>`, and `soft-fp.h`. It depends on `FLT_MAX`, `FLT_MIN`, `M_PI`, and SPARC inline assembly operations such as `fdivs`, `fmuls`, and `fdivd`.

## Integration Points

The macro path behind `QP_HANDLE_EXCEPTIONS` uses this helper when a C soft-fp operation needs to reflect IEEE exception flags in the processor state.

## Risks

Risks include compiler optimization around exception-generating code, host FPU state differences, inexact suppression ordering, and reliance on single/double operations to model quad exception side effects.

## Test and Build Signals

Signals include compiling volatile inline assembly and runtime tests that verify invalid, divide-by-zero, overflow, underflow, and inexact flags are observable after `_Qp_*` helpers.
