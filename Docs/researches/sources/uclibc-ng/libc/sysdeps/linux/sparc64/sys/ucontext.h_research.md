# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/sys/ucontext.h

## Purpose

`sys/ucontext.h` defines the SPARC64 `ucontext_t`, machine context, register indices, stack, and signal-mask layout.

## Important APIs and Data Structures

Visible declarations include macros `_SYS_UCONTEXT_H`, `MC_TSTATE`, `MC_PC`, `MC_NPC`, `MC_Y`, `MC_G1`, `MC_G2`, `MC_G3`, `MC_G4`, `MC_G5`, `MC_G6`, `MC_G7`, `MC_O0`, `MC_O1`, `MC_O2`, `MC_O3`, `MC_O4`, `MC_O5`, `and 35 more`, `types or tagged layouts mc_greg_t`, `mc_fpu_t`, `greg_t`, `mcfpu_fregs`, `mcontext_t`, `ucontext_t`, `gwindows_t`, `FQu`, `fpu_fr`, `fpregset_t`, `mc_fq`, `mc_fpu`, `ucontext`, `regs`, `rwindow`, `gwindows`, `fq`, `fpq`, `and 1 more`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are features.h`, `signal.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the `ucontext_t`, `mcontext_t`, `general registers`, `floating registers`, `and register-number macros visible to libc internals or applications; notable gates are _SYS_UCONTEXT_H`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the SPARC64 Linux ABI, compiler preprocessing, and local include inputs `features.h`, `signal.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng SPARC64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

This layout is shared by signal handlers and context-switch routines. Offset or register-index changes can corrupt signal return, `getcontext`, `setcontext`, `and swapcontext`.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
