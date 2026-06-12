# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/jmpbuf-offsets.h

## Purpose
Defines private jmp-buffer layout and unwind tests used by setjmp/longjmp and stack unwinding support on this SPARC ABI.

## Important APIs/Data Structures
Key macros/constants: `O_mask_was_saved=496`, `O_gregs=32`, `O_g1=(O_gregs + 4*8)`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Integrates with `<setjmp.h>`, unwinding support, cancellation/cleanup logic, and any code that assumes jmp-buffer stack comparisons are ABI-correct.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Context code intentionally omits some asynchronous/FPU state; using it outside synchronous switching assumptions can lose state.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. Run setjmp/longjmp and getcontext/makecontext/swapcontext tests that validate stack switching, linked contexts, and signal-mask preservation.
