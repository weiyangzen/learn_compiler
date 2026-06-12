# Research: sources/newlib-cygwin/newlib/libc/machine/z8k/setjmp.S

## Purpose
`setjmp.S` implements Z8000 `_setjmp` and `_longjmp`, saving enough execution context in a jump buffer to return later from `_longjmp` as if `_setjmp` had returned again.

## Important APIs/data structures
The exported symbols are `_setjmp` and `_longjmp`. The jump buffer layout stores the saved program counter plus selected register pairs for frame pointer, stack pointer, and callee/state registers. Layout offsets differ between segmented Z8001 and unsegmented builds and between `__STD_CALL__` and default calling conventions.

## Control flow
`_setjmp` obtains the return address from the current stack frame, stores it and the selected registers into the user-provided buffer, returns zero, and uses `ret t` where appropriate. `_longjmp` loads the buffer pointer and requested return value, restores the saved registers and stack pointer, adjusts the stack past the original return address, then jumps to the saved program counter so execution resumes at the `_setjmp` call site.

## Dependencies
The file depends on Z8000 register naming, segmented versus unsegmented assembler modes, and exact ABI stack layout for both `__STD_CALL__` and default calls. It is also tied to the C library's `jmp_buf` size and layout for Z8K.

## Integration points
This source is built into the Z8K libc archive by `Makefile.inc` and backs `<setjmp.h>` operations on the target. It must agree with compiler register preservation rules and any C header definition of the jump buffer.

## Risks
Any mismatch in buffer offsets corrupts restored control flow. Longjmp return-value semantics require returning the supplied value, with standard C normally mapping zero to one; if that normalization is handled elsewhere or absent, behavior must be checked. Stack-pointer restoration is highly sensitive to calling convention and segmented-address width.

## Test/build signals
Tests should cover basic setjmp returning zero, longjmp returning nonzero, nested calls, register preservation across longjmp, and both segmented and unsegmented build modes. ABI tests should verify the jump buffer size and offsets match the assembly expectations.
