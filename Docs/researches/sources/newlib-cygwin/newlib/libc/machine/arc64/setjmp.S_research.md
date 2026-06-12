# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/setjmp.S

Purpose: Implements ARC64 `setjmp` and `longjmp`.

Important APIs/data structures: Exports `setjmp` and `longjmp`. Uses `REG_ST`, `REG_LD`, and `REG_SZ` from `sys/asm.h` to store pointer-sized registers in `jmp_buf`.

Control flow: `setjmp` stores callee-saved registers, stack pointer, frame state, and return address, then returns zero. `longjmp` restores the saved state, converts a zero requested return value to one, and jumps back to the saved continuation.

Dependencies: Includes `<sys/asm.h>` and therefore requires ARC64 ARCH32 or ARCH64 mode.

Integration points: Must match the ARC64 `jmp_buf` layout used by headers and C library code.

Risks: ABI layout mismatches are severe; pointer-size abstraction must be correct in both ARCH32 and ARCH64 modes.

Test/build signals: Nonlocal jump tests should verify register preservation, zero-to-one result conversion, and builds for both pointer modes.
