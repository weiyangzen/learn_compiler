# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/fpu_control.h

## Purpose
Defines the SPARC floating-point control word masks, defaults, and inline assembler accessors for reading and writing the FSR.

## Important APIs/Data Structures
Key macros/constants: `_FPU_CONTROL_H=1`, `_FPU_MASK_IM=0x08000000`, `_FPU_MASK_OM=0x04000000`, `_FPU_MASK_UM=0x02000000`, `_FPU_MASK_ZM=0x01000000`, `_FPU_MASK_PM=0x00800000`, `_FPU_EXTENDED=0x00000000`, `_FPU_DOUBLE=0x20000000`, `_FPU_80BIT=0x30000000`, `_FPU_SINGLE=0x10000000`, `_FPU_RC_DOWN=0xc0000000`, `_FPU_RC_UP=0x80000000. Data structures/types include unsigned`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Includes `features.h`, `bits/wordsize.h`.

## Integration Points
Included by floating-point environment users inside libc/libm and by code that needs direct FSR control on SPARC.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Inline assembler width differs between 32-bit and 64-bit word sizes; using the wrong FSR load/store width corrupts control state.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros.
