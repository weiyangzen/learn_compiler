# Research: sources/newlib-cygwin/newlib/libc/machine/crx/sys/asm.h

## Purpose
Defines CRX inline-assembly intrinsic macros for direct instruction access from C.

## Important APIs/Data Structures
Important macro APIs cover arithmetic (`_add*`, `_sub*`), bit operations, compare, count-leading operations, interrupt control, exceptions, loads/stores, multiply/MAC, min/max, processor-register access, and more. Each macro emits CRX assembly via GCC `__asm__` constraints.

## Control Flow
No standalone flow; macro use injects one or more target instructions into the caller. Immediate validity is explicitly the caller’s responsibility.

## Dependencies
Depends on GCC-style inline assembly and CRX instruction mnemonics/constraints. It is included by CRX syscall support headers.

## Integration Points
Used by low-level CRX runtime, syscall, and hardware-control code needing compiler-visible intrinsics.

## Risks
Risks include bad constraints, missing `volatile`/clobbers, unchecked immediate ranges, and macros that assume operand widths or register classes the compiler cannot satisfy.

## Test/Build Signals
Compile representative users and inspect generated CRX assembly, especially memory, condition-code, and special-register macros.
