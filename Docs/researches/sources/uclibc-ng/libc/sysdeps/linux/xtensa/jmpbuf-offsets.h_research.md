# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/jmpbuf-offsets.h

## Purpose

Defines symbolic offsets into Xtensa `jmp_buf` for stack and program-counter fields.

## Important APIs/Data Structures

Important macros are `JB_SP` and `JB_PC`; they are consumed by unwind helpers and assembly setjmp/longjmp code.

## Control Flow

There is no runtime flow. The preprocessor substitutes these offsets into code that inspects or restores jump buffers.

## Dependencies

Depends on the array layout in `bits/setjmp.h` and the implementation convention used by `setjmp.S`/`__longjmp.S`.

## Integration Points

Integrated with `jmpbuf-unwind.h` and non-local jump support.

## Risks

Changing these values without changing the actual jmp buffer layout breaks unwinding and longjmp target checks.

## Test/Build Signals

Build signal is successful compilation of unwind/setjmp users; runtime signal is correct stack-unwind detection across setjmp frames.
