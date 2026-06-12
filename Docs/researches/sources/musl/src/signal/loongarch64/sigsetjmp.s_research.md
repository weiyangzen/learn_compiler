# Research: sources/musl/src/signal/loongarch64/sigsetjmp.s

## Purpose

Architecture-specific loongarch64 sigsetjmp prologue that saves machine context before tail-calling shared signal-mask handling.

## Important APIs/Data Structures

Assembly-visible labels/symbols include: `sigsetjmp`, `__sigsetjmp`.

## Control Flow

The architecture prologue saves the normal setjmp machine state, records whether the caller asked to save the signal mask, and transfers to the shared sigsetjmp tail code for mask storage.

## Dependencies

Behavior depends on hidden internal ABI symbols.

## Integration Points

Symbols such as `sigsetjmp`, `__sigsetjmp` integrate this file with the process/thread signal API, sigset_t manipulation helpers, architecture restorer trampolines, and kernel rt_signal syscalls.

## Risks

- Register save/restore offsets must match the architecture jmp_buf, signal frame, or thread ABI exactly; small layout drift can corrupt control flow.

- Assembler visibility, hidden labels, and syscall/trap sequences are build- and linker-sensitive across architectures.

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Signal masks, restorer trampolines, and async interruption semantics are sensitive to races and reserved signal bits.

## Test/Build Signals

- Build signal: `sources/musl/src/signal/loongarch64/sigsetjmp.s` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: signal delivery, sigset operations, waits, restorer paths, and legacy wrappers match POSIX behavior under blocked, pending, ignored, and handled signals.
