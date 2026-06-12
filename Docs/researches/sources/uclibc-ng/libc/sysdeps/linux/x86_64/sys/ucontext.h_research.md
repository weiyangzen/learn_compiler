# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/sys/ucontext.h

## Purpose

`sys/ucontext.h` defines the x86_64 `ucontext_t`, machine context, register indices, stack, and signal-mask layout.

## Important APIs and Data Structures

Visible declarations include macros `_SYS_UCONTEXT_H`, `NGREG`, `REG_R8`, `REG_R9`, `REG_R10`, `REG_R11`, `REG_R12`, `REG_R13`, `REG_R14`, `REG_R15`, `REG_RDI`, `REG_RSI`, `REG_RBP`, `REG_RBX`, `REG_RDX`, `REG_RAX`, `REG_RCX`, `REG_RSP`, `and 23 more`, `types or tagged layouts greg_t`, `mcontext_t`, `ucontext_t`, `_libc_fpxreg`, `_libc_xmmreg`, `_libc_fpstate`, `ucontext`, `_libc_fpreg`, `with`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are features.h`, `signal.h`, `bits/wordsize.h`, `bits/sigcontext.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the `ucontext_t`, `mcontext_t`, `general registers`, `floating registers`, `and register-number macros visible to libc internals or applications; notable gates are _SYS_UCONTEXT_H`, `__WORDSIZE == 64`, `__USE_GNU`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `features.h`, `signal.h`, `bits/wordsize.h`, `bits/sigcontext.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

This layout is shared by signal handlers and context-switch routines. Offset or register-index changes can corrupt signal return, `getcontext`, `setcontext`, `and swapcontext`.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
