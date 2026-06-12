# Research: sources/newlib-cygwin/newlib/libc/machine/arc/setjmp.S

Purpose: Implements ARC `setjmp` and `longjmp`, preserving enough execution state to resume a saved stack context.

Important APIs/data structures: Exports `setjmp` and `longjmp`. The jump buffer stores callee-saved registers, stack pointer, frame pointer where applicable, blink/return state, and optional ARC HS extension registers for FPU/DSP/multiply features.

Control flow: `setjmp` stores the current context into the buffer passed in `r0` and returns zero. `longjmp` restores the saved context, normalizes a zero second argument to a return value of one, and branches to the saved return address.

Dependencies: Uses raw ARC assembly and feature macros including `__ARC700__`, `__ARCEM__`, `__ARCHS__`, FPU, DSP, and multiply-extension flags.

Integration points: Provides libc nonlocal jump semantics for C code and must match newlib's `jmp_buf` layout for ARC.

Risks: Any mismatch between saved-register layout and headers breaks ABI. Optional extension-register saves are particularly sensitive to compiler target macros.

Test/build signals: ABI tests for `setjmp`/`longjmp`, nonzero and zero longjmp values, preserved callee-saved registers, and builds across ARC core variants.
