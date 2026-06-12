# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/swapcontext.S

## Purpose

Implements Xtensa `swapcontext`, saving the current context and activating another.

## Important APIs/Data Structures

Exports `__swapcontext` and weak-aliases `swapcontext`. It combines `getcontext`-style register saves with `setcontext`-style restore from another `ucontext_t`.

## Control Flow

The function saves current machine context into `oucp`, arranges for that saved context to return zero when resumed, then restores `ucp` so execution continues in the target context.

## Dependencies

Depends on `sysdep.h`, `ucontext_i.h`, and the exact machine context fields from `sys/ucontext.h`.

## Integration Points

Integrated with `getcontext`, `setcontext`, `makecontext`, and cooperative user-level context switching.

## Risks

The risk is asymmetry between the save and restore halves, especially with register windows and saved return values.

## Test/Build Signals

Signals are context switching tests where execution alternates between two contexts and resumes the original context with expected return values.
