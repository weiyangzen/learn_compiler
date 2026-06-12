# Research: sources/musl/src/thread/aarch64/syscall_cp.s

## Purpose

provides the aarch64 assembly cancellation-point syscall wrapper with visible begin/end labels.

## Important APIs/Data Structures

Assembly-visible labels/symbols include: `__cp_begin`, `__cp_end`, `__cp_cancel`, `__syscall_cp_asm`.

## Control Flow

The assembly follows the target ABI entry convention, uses register-level loops or direct syscall/trampoline setup, and returns through the architecture ABI. Branches are limited to alignment, length, or child/parent result cases.

## Dependencies

Runtime/library helpers referenced include: `syscall`.

Behavior depends on cancellation-point syscall handling, hidden internal ABI symbols.

## Integration Points

Symbols such as `__cp_begin`, `__cp_end`, `__cp_cancel`, `__syscall_cp_asm` integrate this file with musl pthread/runtime internals, TLS setup, cancellation points, futex synchronization, and architecture thread startup.

## Risks

- Register save/restore offsets must match the architecture jmp_buf, signal frame, or thread ABI exactly; small layout drift can corrupt control flow.

- Assembler visibility, hidden labels, and syscall/trap sequences are build- and linker-sensitive across architectures.

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Cancellation, futex wait/wake ordering, and TLS/thread-pointer setup can deadlock or corrupt thread-local state if memory ordering is changed casually.

## Test/Build Signals

- Build signal: `sources/musl/src/thread/aarch64/syscall_cp.s` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: thread tests cover TLS access, clone startup, cancellation points, futex wakeups/timeouts, lock contention, and self-unmap exit paths.
