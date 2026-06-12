# Research: sources/newlib-cygwin/newlib/libc/machine/arm/setjmp.S

Purpose: Implements ARM `setjmp` and `longjmp` with support for ARM, Thumb, FP/MVE state, PAC, and BTI feature handling.

Important APIs/data structures: Exports `setjmp`/`longjmp` through prefixed symbol macros. Defines jump-buffer layout sizes for core registers, FP registers, and PAC storage. Saves callee-saved core registers, stack pointer, link register, and optional floating-point/MVE state.

Control flow: `setjmp` records current execution context and returns zero. `longjmp` restores saved registers, handles a zero requested return value by returning one, restores optional FP/PAC state, and returns to the saved location with instruction-set-aware return sequences.

Dependencies: Includes `arm-acle-compat.h`; depends on ELF symbol metadata, Thumb/ARM ISA macros, `__ARM_FP`, `__ARM_FEATURE_MVE`, PAC, BTI, APCS, and compiler-version conditions.

Integration points: Must match ARM newlib `jmp_buf` layout and architecture security feature conventions.

Risks: This is ABI-sensitive. PAC/BTI and FP/MVE optional areas must match headers and compiler expectations or nonlocal jumps corrupt state.

Test/build signals: Run setjmp/longjmp ABI tests under ARM, Thumb, Thumb-2, FP/MVE, PAC, and BTI configurations where available.
