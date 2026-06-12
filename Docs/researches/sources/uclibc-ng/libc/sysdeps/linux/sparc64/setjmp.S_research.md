# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/setjmp.S

## Purpose
Implements the SPARC64 or SPARC32 non-local jump entry points and aliases, binding `setjmp` storage to the architecture context layout used by `longjmp`.

## Important APIs/Data Structures
Symbols: `_setjmp`, `setjmp`, `__sigsetjmp`.

## Control Flow
Setjmp paths record the return continuation and optional signal-mask flag in the jmp buffer; longjmp overwrites the saved return value and jumps through `setcontext`-style restoration.

## Dependencies
Includes `sysdep.h`, `jmpbuf-offsets.h. Depends on local sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Integrates with `<setjmp.h>`, unwinding support, cancellation/cleanup logic, and any code that assumes jmp-buffer stack comparisons are ABI-correct.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Context code intentionally omits some asynchronous/FPU state; using it outside synchronous switching assumptions can lose state.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Run setjmp/longjmp and getcontext/makecontext/swapcontext tests that validate stack switching, linked contexts, and signal-mask preservation.
