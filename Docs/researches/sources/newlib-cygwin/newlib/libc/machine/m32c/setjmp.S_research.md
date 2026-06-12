# Research: sources/newlib-cygwin/newlib/libc/machine/m32c/setjmp.S

## Purpose
This assembly file implements `m32c` machine-specific `setjmp` and `longjmp` for newlib.

## Important APIs/data structures
The public APIs are `setjmp(jmp_buf)` and `longjmp(jmp_buf, int)` with target-specific symbol prefixing where required. The important data structure is the architecture-defined `jmp_buf`, treated here as a fixed register save area whose offsets must match the public headers and ABI.

## Control flow
The file has separate 16-bit and 24-bit implementations. Each creates a stack frame, pushes relevant registers, copies that frame into jmp_buf with `smovf`, and longjmp restores the frame before using the normal return sequence.

## Dependencies
It depends on the target assembler syntax, register names, stack frame rules, and C ABI definition of which registers and control state must survive a nonlocal jump.

## Integration points
`m32c/Makefile.inc` includes this file so libc supplies the target override. The implementation must match compiler-generated calls and the jmp_buf size/layout exposed through newlib headers for the same architecture.

## Risks
Risks include stale jmp_buf offsets, missing special registers, failure to convert a zero longjmp value to one, stack restoration ordering mistakes, and ABI drift between compiler expectations and hand-written assembly.

## Test/build signals
Build signals are successful target assembly and link visibility for setjmp/longjmp. Runtime tests should verify normal zero return, nonzero longjmp return, zero-to-one normalization, preserved callee-saved registers, and jumping across several stack depths.
