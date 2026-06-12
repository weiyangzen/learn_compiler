# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/jmpbuf-offsets.h

## Purpose
This file belongs to the `riscv64 non-local jump implementation. It defines the saved register buffer contract or assembly entry points used by setjmp`, `_setjmp`, `sigsetjmp`, `and longjmp`-family unwinding.

## Important APIs/Data Structures
- Macros/constants: `JB_FRAME_ADDRESS`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `jmpbuf-unwind.h`. External coupling: the architecture register ABI and exact saved-state offsets shared with assembly.

## Integration Points
Compiled or included as part of the architecture sysdeps layer and consumed by higher-level generic libc code through weak aliases, hidden definitions, or public header inclusion.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `riscv64` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
