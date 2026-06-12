# Research: sources/newlib-cygwin/newlib/libc/machine/mep/setjmp.S

## Purpose
This assembly file implements `mep` machine-specific `setjmp` and `longjmp` for newlib.

## Important APIs/data structures
The public APIs are `setjmp(jmp_buf)` and `longjmp(jmp_buf, int)` with target-specific symbol prefixing where required. The important data structure is the architecture-defined `jmp_buf`, treated here as a fixed register save area whose offsets must match the public headers and ABI.

## Control flow
The file saves a 19-word register image covering `$0` through `$15`, `$pc`, and optional `$hi/$lo` depending on the `$opt` state. longjmp restores stack early to stage the return value, restores registers, and returns through `$lp`.

## Dependencies
It depends on the target assembler syntax, register names, stack frame rules, and C ABI definition of which registers and control state must survive a nonlocal jump.

## Integration points
`mep/Makefile.inc` includes this file so libc supplies the target override. The implementation must match compiler-generated calls and the jmp_buf size/layout exposed through newlib headers for the same architecture.

## Risks
Risks include stale jmp_buf offsets, missing special registers, failure to convert a zero longjmp value to one, stack restoration ordering mistakes, and ABI drift between compiler expectations and hand-written assembly.

## Test/build signals
Build signals are successful target assembly and link visibility for setjmp/longjmp. Runtime tests should verify normal zero return, nonzero longjmp return, zero-to-one normalization, preserved callee-saved registers, and jumping across several stack depths.
