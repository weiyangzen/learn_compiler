# Research: sources/newlib-cygwin/newlib/libc/include/setjmp.h

## Purpose
This public header exposes non-local jump APIs by importing the machine-specific buffer layout and declaring `setjmp`/`longjmp`.

## Important APIs/data structures
It obtains `jmp_buf` from `<machine/setjmp.h>` and declares `setjmp(jmp_buf)` and `longjmp(jmp_buf, int)`. Depending on the machine header and visibility, `sigjmp_buf`, `sigsetjmp`, and `siglongjmp` may also be available.

## Control flow
The header includes `_ansi.h` and `machine/setjmp.h`, then wraps function declarations in C linkage. Machine-specific preprocessor logic is delegated to `machine/setjmp.h`.

## Dependencies
It depends on `<_ansi.h>` and `<machine/setjmp.h>`.

## Integration points
C library users include this header for `setjmp` and `longjmp`. Compiler builtins and target assembly must agree with the `jmp_buf` layout selected by the machine header.

## Risks
The declared API is simple but the backing buffer is ABI-critical. `longjmp` must not return, and misuse across invalid stack frames remains undefined behavior.

## Test/build signals
Tests should compile C and C++ users, verify `setjmp` return values before and after `longjmp`, and validate signal-mask variants where exposed.
