# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/sys/ucontext.h

## Purpose

`sys/ucontext.h` defines the Tile `ucontext_t`, machine context, register indices, stack, and signal-mask layout.

## Important APIs and Data Structures

Visible declarations include macros `_SYS_UCONTEXT_H`, `__ctx`, `NGREG`, `REG_FP`, `REG_TP`, `REG_SP`, `REG_LR`, `__need_int_reg_t`, `types or tagged layouts greg_t`, `mcontext_t`, `ucontext_t`, `ucontext`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are features.h`, `signal.h`, `bits/sigcontext.h`, `arch/abi.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the `ucontext_t`, `mcontext_t`, `general registers`, `floating registers`, `and register-number macros visible to libc internals or applications; notable gates are _SYS_UCONTEXT_H`, `__USE_MISC`, `__USE_GNU`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the Tile Linux ABI, compiler preprocessing, and local include inputs `features.h`, `signal.h`, `bits/sigcontext.h`, `arch/abi.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng Tile sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

This layout is shared by signal handlers and context-switch routines. Offset or register-index changes can corrupt signal return, `getcontext`, `setcontext`, `and swapcontext`.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
