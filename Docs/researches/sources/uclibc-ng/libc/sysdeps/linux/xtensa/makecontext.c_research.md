# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/makecontext.c

## Purpose

Builds an Xtensa `ucontext_t` so a later `setcontext`/`swapcontext` starts a specified function with variadic integer arguments.

## Important APIs/Data Structures

Defines `__makecontext` and weak-aliases `makecontext`. It writes `uc_mcontext.sc_pc`, `sc_a[]` registers, stack pointer, function pointer/FDPIC descriptor, `uc_link`, argument count, and spill areas.

## Control Flow

The function aligns the target stack, reserves argument/spill space according to call0 or windowed ABI rules, copies variadic arguments into registers and stack slots, and points the saved PC at `__start_context`.

## Dependencies

Depends on `sysdep.h`, `<stdarg.h>`, `<stdint.h>`, `<string.h>`, `<ucontext.h>`, and the assembly trampoline `__start_context`.

## Integration Points

Integrated with the optional ucontext API set and directly coupled to `__start_context.S` argument-loading rules.

## Risks

Stack layout is the main risk. ABI differences, FDPIC descriptors, and argument-count thresholds must stay synchronized with the trampoline.

## Test/Build Signals

Signals are `UCLIBC_HAS_CONTEXT_FUNCS` builds for both ABIs and runtime tests passing 0, 1-2, 3-6, and more than 6 arguments through makecontext.
