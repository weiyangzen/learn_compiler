# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/__start_context.S

## Purpose

Provides the assembly trampoline that starts a function installed by `makecontext` and handles the continuation when that function returns.

## Important APIs/Data Structures

Exports `__start_context` for both call0 and windowed ABIs. It consumes registers initialized by `makecontext`: function pointer/descriptor, `uc_link`, argument count, and FDPIC GOT state when applicable.

## Control Flow

The trampoline loads pending arguments from the prepared stack into Xtensa argument registers, calls the target function, then either calls `setcontext(uc_link)` or `_exit(0)` if there is no successor context.

## Dependencies

Depends on `sysdep.h`, FDPIC macros, `setcontext`, `_exit`, and the stack/register layout created in `makecontext.c`.

## Integration Points

Integrated with `makecontext`, `setcontext`, and `swapcontext` when `UCLIBC_HAS_CONTEXT_FUNCS` enables this source in `Makefile.arch`.

## Risks

The risk is mismatch between C-side stack construction and assembly-side argument loading. FDPIC function descriptors and ABI-specific call instructions make cross-configuration testing important.

## Test/Build Signals

Build signals are assembly under `__XTENSA_CALL0_ABI__` and `__XTENSA_WINDOWED_ABI__`; runtime signals are makecontext functions receiving all arguments and returning into `uc_link` or exiting cleanly.
