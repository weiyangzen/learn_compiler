# Research: sources/musl/src/thread/aarch64/__unmapself.s

## Purpose

Architecture-specific aarch64 thread runtime assembly for `__unmapself`.

## Important APIs/Data Structures

Assembly-visible labels/symbols include: `__unmapself`.

Kernel-facing API names referenced in the implementation include: `SYS_munmap`, `SYS_exit`.

## Control Flow

The assembly follows the target ABI entry convention, uses register-level loops or direct syscall/trampoline setup, and returns through the architecture ABI. Branches are limited to alignment, length, or child/parent result cases.

## Dependencies

Kernel ABI dependencies include: `SYS_munmap`, `SYS_exit`.

## Integration Points

Symbols such as `__unmapself` integrate this file with musl pthread/runtime internals, TLS setup, cancellation points, futex synchronization, and architecture thread startup.

## Risks

- Register save/restore offsets must match the architecture jmp_buf, signal frame, or thread ABI exactly; small layout drift can corrupt control flow.

- Assembler visibility, hidden labels, and syscall/trap sequences are build- and linker-sensitive across architectures.

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Cancellation, futex wait/wake ordering, and TLS/thread-pointer setup can deadlock or corrupt thread-local state if memory ordering is changed casually.

## Test/Build Signals

- Build signal: `sources/musl/src/thread/aarch64/__unmapself.s` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: thread tests cover TLS access, clone startup, cancellation points, futex wakeups/timeouts, lock contention, and self-unmap exit paths.
