# Research: sources/musl/src/signal/x32/restore.s

## Purpose

Architecture-specific x32 signal restorer entry code that invokes the kernel sigreturn/rt_sigreturn path after a signal handler returns.

## Important APIs/Data Structures

Assembly-visible labels/symbols include: `__restore_rt`.

Kernel-facing API names referenced in the implementation include: `SYS_rt_sigreturn`.

## Control Flow

The restorer entry is reached by kernel signal-frame return code. It loads the architecture-specific syscall number or trap sequence for sigreturn/rt_sigreturn and transfers control to the kernel so the interrupted context can be restored.

## Dependencies

Runtime/library helpers referenced include: `syscall`.

Kernel ABI dependencies include: `SYS_rt_sigreturn`.

Behavior depends on hidden internal ABI symbols.

## Integration Points

Symbols such as `__restore_rt` integrate this file with the process/thread signal API, sigset_t manipulation helpers, architecture restorer trampolines, and kernel rt_signal syscalls.

## Risks

- Register save/restore offsets must match the architecture jmp_buf, signal frame, or thread ABI exactly; small layout drift can corrupt control flow.

- Assembler visibility, hidden labels, and syscall/trap sequences are build- and linker-sensitive across architectures.

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Signal masks, restorer trampolines, and async interruption semantics are sensitive to races and reserved signal bits.

## Test/Build Signals

- Build signal: `sources/musl/src/signal/x32/restore.s` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: signal delivery, sigset operations, waits, restorer paths, and legacy wrappers match POSIX behavior under blocked, pending, ignored, and handled signals.
