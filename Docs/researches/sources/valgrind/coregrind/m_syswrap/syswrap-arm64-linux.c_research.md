# Research: sources/valgrind/coregrind/m_syswrap/syswrap-arm64-linux.c

## Purpose

`syswrap-arm64-linux.c` provides Valgrind coregrind's ARM64/Linux-specific syscall wrapping layer. It is compiled only when `VGP_arm64_linux` is defined, and it bridges ARM64 ABI details to Valgrind's generic and Linux syscall wrapper framework.

The file has three main jobs:

- Define ARM64-specific stack/thread bootstrap helpers for clone-like thread creation.
- Provide platform-local PRE/POST wrappers for syscalls whose ARM64 behavior needs special handling.
- Build the ARM64/Linux syscall number table used by `ML_(get_linux_syscall_entry)` to dispatch syscall wrappers.

## Important APIs/Data Structures

- `ML_(call_on_new_stack_0_1)(Addr stack, Addr retaddr, void (*f)(Word), Word arg1)`: assembly helper that switches `sp` to a supplied stack, installs `x30` as the return address, clears most integer registers, and branches to `f(arg1)`.
- `do_syscall_clone_arm64_linux`: assembly routine matching the clone helper profile declared in `priv_syswrap-linux.h`. It reshapes Valgrind's clone arguments into the ARM64 Linux syscall ABI, performs `svc 0`, and in the child calls the saved thread function before issuing `exit`.
- `VG_(cleanup_thread)(ThreadArchState* arch)`: ARM64 hook for architecture-specific thread cleanup. It is intentionally empty because this target has no file-local arch cleanup work.
- `PRE(sys_fadvise64)`: records ARM64 `fadvise64` argument reads.
- `PRE(sys_mmap)`: validates/registers `mmap` arguments and delegates mapping policy to `ML_(generic_PRE_sys_mmap)`.
- `PRE(sys_rt_sigreturn)`: restores guest signal-frame state using `VG_(sigframe_destroy)(tid, True)` and sets syscall flags so the syscall driver does not overwrite restored guest registers.
- `PRE(sys_ptrace)` / `POST(sys_ptrace)`: marks ptrace input/output memory based on request type and delegates regset/traceme details to Linux helpers.
- `syscall_main_table[]`: static `SyscallTableEntry` array mapping ARM64 Linux `__NR_*` numbers to wrapper entries.
- `ML_(get_linux_syscall_entry)(UInt sysno)`: lookup API used by the syscall dispatcher to return the table entry for a syscall number, or `NULL` when unsupported/unmapped.

The table entry macros encode wrapper provenance and whether a POST hook exists:

- `GENX_` / `GENXY`: generic wrappers from `priv_syswrap-generic.h`.
- `LINX_` / `LINXY`: Linux wrappers from `priv_syswrap-linux.h`.
- `PLAX_` / `PLAXY`: ARM64/Linux wrappers declared in this file.

## Control Flow

For clone handling, Valgrind enters `do_syscall_clone_arm64_linux` with a function pointer, child stack, clone flags, function argument, child TID pointer, parent TID pointer, and TLS pointer in ARM64 argument registers. The helper reserves 16 bytes on the child stack, stores the function pointer and argument there, moves arguments into the kernel's ARM64 clone layout, loads `x8` with `__NR_clone`, and executes `svc 0`.

After the clone syscall returns, parent/error paths return directly with the kernel result in `x0`. The child path sees return value zero, pops the saved function pointer and argument from the new stack, calls the function via `blr`, then exits the child thread/process with the function result via `__NR_exit`. If `exit` unexpectedly returns, the assembly emits an invalid word.

Normal syscall dispatch flows through `ML_(get_linux_syscall_entry)`. The function computes the array size, treats syscall numbers below that size as direct indexes, rejects holes whose `before` hook is `NULL`, and otherwise returns the matching `SyscallTableEntry`. Syscall numbers outside the table return `NULL`. Commented-out ARM private syscall handling remains from ARM32-style code but is inactive for ARM64.

Platform PRE/POST wrappers participate in the standard Valgrind syscall lifecycle:

- PRE hooks print trace information, declare register reads, mark guest memory reads/writes, set status for emulated syscalls, and set syscall flags.
- POST hooks mark memory that the kernel wrote after successful syscalls and trigger related Valgrind bookkeeping.
- `sys_rt_sigreturn` is special because it restores register state from a signal frame and sets `SfNoWriteResult` and `SfPollAfter`.

## Dependencies

This file depends on Valgrind core public headers for base types, kernel ABI constants, thread state, address-space management, assertions, printing, signals, options, scheduling, signal-frame destruction, syscall interfaces, and tool callbacks. It also depends on private syscall wrapper headers:

- `priv_types_n_macros.h` for wrapper macros and syscall wrapper types.
- `priv_syswrap-generic.h` for generic syscall wrapper declarations.
- `priv_syswrap-linux.h` for Linux-specific wrapper declarations and clone helper expectations.

The implementation assumes ARM64 Linux syscall ABI details:

- Syscall number in `x8`.
- Syscall arguments in `x0` through `x5`.
- Return value in `x0`.
- `svc 0` as the kernel entry instruction.

The syscall table depends on `pub_core_vkiscnums.h` supplying ARM64 Linux `__NR_*` constants and on the generic/Linux wrapper names being available for every mapped table entry.

## Integration Points

`ML_(get_linux_syscall_entry)` is the file's main integration point with coregrind syscall dispatch. It exposes the ARM64/Linux table to the common syscall wrapper engine, which then invokes the `before` and optional `after` hooks in each `SyscallTableEntry`.

The clone assembly integrates with Linux thread creation code declared outside this file. It is part of the path that allows Valgrind to preserve clone's return-twice semantics while starting guest child execution on the requested stack.

`VG_(sigframe_destroy)` integrates the ARM64 `rt_sigreturn` wrapper with Valgrind's signal delivery machinery. The wrapper restores guest register state from Valgrind's signal frame rather than treating the kernel return value as an ordinary syscall result.

`sys_ptrace` integrates with shared Linux ptrace helpers:

- `ML_(linux_PRE_getregset)` and `ML_(linux_POST_getregset)` for `PTRACE_GETREGSET`.
- `ML_(linux_PRE_setregset)` for `PTRACE_SETREGSET`.
- `ML_(linux_POST_traceme)` for `PTRACE_TRACEME`.

`sys_mmap` integrates with `ML_(generic_PRE_sys_mmap)`, letting shared address-space logic decide whether and how the mapping request should proceed.

## Risks

- The file contains explicit `ARM64 FIXME is this correct?` comments above `sys_fadvise64` and `sys_mmap`, so those argument profiles or ABI assumptions deserve extra scrutiny when changing them.
- Clone handling is assembly-level and ABI-sensitive. Register order, stack alignment, TLS pointer placement, and parent/child TID argument order must match the ARM64 Linux kernel ABI and Valgrind's external clone wrapper contract.
- `ML_(get_linux_syscall_entry)` uses syscall number as an array index for numbers below `syscall_main_table_size`. Sparse newer syscall numbers force the array to include holes; missing entries must remain detectable through `before == NULL`.
- Several newer syscalls are intentionally mapped to `sys_ni_syscall` or absent. Kernel/API drift can leave ARM64 applications with syscalls that Valgrind does not wrap.
- `sys_ptrace` intentionally does not validate `ARG3` as local memory because it may address the traced process or a struct offset. Changing this could introduce false memory errors.
- `sys_rt_sigreturn` suppresses normal result writeback. Mistakes in its flags can corrupt restored guest register state or miss signal polling after signal-frame destruction.
- The empty `VG_(cleanup_thread)` is correct only as long as ARM64 has no target-specific thread cleanup state in this layer.

## Test/Build Signals

Build coverage should compile this file only for the ARM64/Linux target with `VGP_arm64_linux` defined. Useful build signals include successful assembly of the inline ARM64 helpers, availability of all `__NR_*` constants used in `syscall_main_table`, and successful linkage against the generic and Linux wrapper symbols referenced by table macros.

Behavioral signals should include ARM64/Linux Valgrind runs that exercise:

- Thread creation through `clone`, including parent and child return paths, TLS setup, child stack use, and child function exit status.
- `mmap` requests with varied protections, flags, file descriptors, and offsets.
- Signal delivery and `rt_sigreturn`, checking that guest registers are restored and later signals are polled.
- `ptrace` request families that write output buffers, read `siginfo_t`, use regsets, and call `PTRACE_TRACEME`.
- Syscall dispatch for low-numbered contiguous syscalls and high-numbered entries such as io_uring, openat2, landlock, LSM, mseal, and file attribute calls.

No standalone tests are defined in this file. The practical signals are target builds plus Valgrind core/syswrap regression tests and ARM64 guest programs that invoke the mapped syscalls.
