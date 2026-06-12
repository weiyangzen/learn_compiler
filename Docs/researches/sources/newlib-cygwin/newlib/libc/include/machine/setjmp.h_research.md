# Research: sources/newlib-cygwin/newlib/libc/include/machine/setjmp.h

## Purpose
This machine header defines the target-specific storage shape for `jmp_buf` and, on POSIX-visible Cygwin/RTEMS builds, `sigjmp_buf` and signal-mask-aware jump macros.

## Important APIs/data structures
It defines `_JBLEN`, optional `_JBTYPE`, `jmp_buf`, `sigjmp_buf`, `_SAVEMASK`, `_SIGMASK`, `sigsetjmp`, `siglongjmp`, `_setjmp`, and `_longjmp`. It contains architecture-specific buffer sizing for many targets including ARM, AArch64, x86, RISC-V, PowerPC, MIPS, SPU, Nios II, RX, and embedded architectures.

## Control flow
The file is a large preprocessor dispatch table keyed by target architecture macros. Once `_JBLEN` is selected, it typedefs `jmp_buf` as an array of `_JBTYPE` or `int`. A later POSIX block includes `<signal.h>`, computes extra signal-mask storage, and maps signal jump operations to functions or macros.

## Dependencies
The POSIX signal-jump block includes `<signal.h>` and may use `pthread_sigmask` when `_POSIX_THREADS` is defined. It relies on `_BEGIN_STD_C`, `_END_STD_C`, feature visibility macros, and target compiler macros.

## Integration points
`setjmp.h` includes this file to expose the public non-local jump API. Assembly implementations, compiler builtins, and signal handling code must agree with the selected buffer layout.

## Risks
Every `_JBLEN` and `_JBTYPE` value is ABI-sensitive. Under-sizing the buffer can corrupt saved registers; wrong alignment can break floating-point register save/restore; signal-mask macro behavior must match POSIX visibility and threading choices.

## Test/build signals
Non-local jump tests should validate register preservation, stack unwinding behavior, signal-mask save/restore, and C++ compilation. Architecture builds should compare `sizeof(jmp_buf)` with implementation expectations.
