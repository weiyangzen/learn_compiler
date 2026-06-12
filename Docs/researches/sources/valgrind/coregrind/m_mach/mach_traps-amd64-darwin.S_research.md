# Research: sources/valgrind/coregrind/m_mach/mach_traps-amd64-darwin.S

## Purpose

`mach_traps-amd64-darwin.S` defines AMD64 Darwin assembly entry points for Mach traps needed by Valgrind without depending on libSystem wrappers.

## Important APIs and Data Structures

- Exported trap symbols include `_task_self_trap`, `_thread_self_trap`, `_mach_msg_trap`, `_mach_reply_port`, `_swtch_pri`, `_semaphore_wait`, `_semaphore_signal`, `_semaphore_signal_thread`, and `_semaphore_wait_signal`.
- On Darwin 13+, `_mach_msg2_trap` is also exported.
- Each wrapper loads the `__NR_*` trap number into `%rax`, copies `%rcx` to `%r10` for the syscall ABI, executes `syscall`, and returns.

## Control Flow

Every function is a straight-line syscall shim. There is no error translation or register preservation beyond the platform calling convention. The C wrappers in `mach_basics.c` and `mach_msg.c` provide higher-level behavior.

## Dependencies

The assembly includes `pub_core_basics_asm.h` and Darwin syscall numbers from `vki/vki-scnums-darwin.h`. It is compiled only for `VGP_amd64_darwin` and ends with `MARK_STACK_NO_EXEC`.

## Integration Points

`mach_basics.c` calls task/thread/reply-port traps, and `mach_msg.c` calls message traps. Semaphore and scheduling trap symbols support other Darwin Mach synchronization code in the core.

## Risks

Correctness depends on AMD64 Darwin syscall ABI details, especially the `%rcx` to `%r10` move. Missing or wrong trap numbers would fail at runtime with little diagnostic context. Conditional `mach_msg2_trap` must match the Darwin version used by `mach_msg.c`.

## Test and Build Signals

Signals include successful amd64 Darwin assembly builds, non-executable-stack marking, valid task/thread self ports at startup, working Mach messages, and semaphore operations under Valgrind's Darwin runtime.
