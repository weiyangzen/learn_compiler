# Research: sources/newlib-cygwin/newlib/libc/include/machine/ieeefp.h

## Purpose
This header maps target architecture macros to Newlib floating-point format capabilities, especially IEEE endian layout, 32-bit-double targets, math implementation selection, and exception support.

## Important APIs/data structures
It defines macros such as `__IEEE_BIG_ENDIAN`, `__IEEE_LITTLE_ENDIAN`, `__IEEE_BYTES_LITTLE_ENDIAN`, `_DOUBLE_IS_32BITS`, `_FLOAT_ARG`, `_SUPPORTS_ERREXCEPT`, `__DOUBLE_TYPE`, `__FLOAT_TYPE`, `__OBSOLETE_MATH_DEFAULT`, and `__OBSOLETE_MATH`. For SPU it also supplies finite/NaN/infinity helpers because SPU float lacks normal IEEE exceptional values.

## Control flow
The file only runs its architecture detection when neither endian macro is already defined. It contains a long sequence of target-specific `#ifdef` branches, then defaults obsolete math behavior to enabled unless a target selects the newer math path. It ends with an error if no IEEE endian macro was selected.

## Dependencies
There are no includes in this file. It depends entirely on compiler and target predefined macros such as `__arm__`, `__aarch64__`, `__riscv`, `__x86_64__`, `__CYGWIN__`, and many embedded architecture macros.

## Integration points
`math.h`, `machine/ieee.h`, `machine/_endian.h`, and floating-point math implementations consume these macros. It is the shared target-dispatch layer that keeps math and endian assumptions aligned.

## Risks
Adding or changing a target branch can alter math error handling, `double` size assumptions, and byte-order interpretation. The explicit `#error` catches unsupported targets but also means new ports must update this file early.

## Test/build signals
Target compiler preprocessing should show one IEEE endian macro and the expected `_DOUBLE_IS_32BITS` and `__OBSOLETE_MATH` values. Math tests for NaN, infinity, denormal, errno, and fenv behavior are key build signals.
