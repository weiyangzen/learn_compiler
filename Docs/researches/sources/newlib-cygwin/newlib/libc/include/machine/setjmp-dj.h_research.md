# Research: sources/newlib-cygwin/newlib/libc/include/machine/setjmp-dj.h

## Purpose
This header provides a DJGPP-style i386 `jmp_buf` structure and direct `setjmp`/`longjmp` declarations for non-Unix, non-RTEMS i386 configurations.

## Important APIs/data structures
It defines `jmp_buf` as an array containing one struct with saved registers `__eax`, `__ebx`, `__ecx`, `__edx`, `__esi`, `__edi`, `__ebp`, `__esp`, `__eip`, `__eflags`, `__sigmask`, `__signum`, and `__exception_ptr`. It declares `setjmp(jmp_buf)` and `longjmp(jmp_buf, int)`.

## Control flow
There is no conditional logic inside this file. The selection happens in `machine/setjmp.h`, which includes this file for the relevant i386 fallback case.

## Dependencies
The header has no includes and assumes the surrounding context supplies C linkage needs if required.

## Integration points
`machine/setjmp.h` includes it when `__i386__` is set and the target is not using the Cygwin, Unix, RTEMS, or IAMCU jmp buffer layout.

## Risks
The exact struct layout is ABI-critical for assembly or compiler builtins implementing `setjmp` and `longjmp`. Any field reordering or type change would corrupt non-local jumps.

## Test/build signals
i386 target tests should cover saving and restoring callee-saved registers, stack pointer, instruction pointer, and signal-related state. Link tests should confirm the declared `setjmp` and `longjmp` symbols match the implementation.
