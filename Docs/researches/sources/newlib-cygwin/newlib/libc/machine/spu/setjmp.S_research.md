# Research: sources/newlib-cygwin/newlib/libc/machine/spu/setjmp.S

## Purpose
Implements SPU `setjmp` and `longjmp`, saving and restoring the SPU call context required to resume execution from a prior stack point.

## Important APIs/Data Structures
Exports assembly symbol(s) `Author`, `setjmp`, `setjmp_ret`, `longjmp`, `longjmp_ret`. The saved state is register/stack-frame oriented rather than represented by C structures in this file.

## Control Flow
The set path stores callee-saved registers, stack pointer, and return information into the jump buffer and returns zero. The long path reloads that state, normalizes a zero requested return value to one, restores the saved stack/control registers, and branches back to the saved continuation.

## Dependencies
Depends on SPU register calling conventions, the `jmp_buf` layout used by newlib headers, and assembler support for quadword loads/stores.

## Integration Points
Provides the machine implementation behind `<setjmp.h>` for SPU programs and must interoperate with compiler-generated prologues.

## Risks
Risks include jump-buffer layout drift, missing preserved registers, stack alignment violations, and returning an incorrect nonzero value from `longjmp`.

## Test/Build Signals
Build signals are successful SPU assembly and exported symbols. Runtime signals are setjmp/longjmp conformance tests across nested calls and preserved-register checks.
