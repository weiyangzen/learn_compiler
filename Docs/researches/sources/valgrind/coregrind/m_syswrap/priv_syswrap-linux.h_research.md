# Research: sources/valgrind/coregrind/m_syswrap/priv_syswrap-linux.h

## Purpose
This header declares Linux-specific, architecture-independent syscall wrappers and Linux architecture helper entry points. It is the central private API for Linux syscall table population and clone/thread integration.

## Important APIs/Data Structures
Thread setup helpers include `ML_(start_thread_NORETURN)`, `ML_(allocstack)`, and `ML_(call_on_new_stack_0_1)`.

`DECL_TEMPLATE(linux, ...)` declares wrappers for Linux-only or Linux-shaped syscalls: clone, futex, epoll, inotify, mq, io_uring, keyctl, fanotify, pkeys, pidfd, Landlock, mount API calls, newer Linux syscalls through 6.x, direct socket/IPС calls, time64 variants, and multiplexors `sys_ipc`/`sys_socketcall`.

Helper declarations such as `ML_(linux_PRE_sys_msgsnd)`, `ML_(linux_POST_sys_getsockopt)`, and ptrace regset helpers support shared implementations that are called both directly and through multiplexors.

Architecture clone helpers include `do_syscall_clone_x86_linux`, `do_syscall_clone_amd64_linux`, `do_syscall_clone_ppc32_linux`, `do_syscall_clone_ppc64_linux`, `do_syscall_clone_s390x_linux`, `do_syscall_clone_arm_linux`, `do_syscall_clone_arm64_linux`, `do_syscall_clone_mips_linux`, `do_syscall_clone_mips64_linux`, `do_syscall_clone_nanomips_linux`, and `do_syscall_clone_riscv64_linux`.

## Control Flow
The header contains declarations only. Linux syscall tables select these wrappers for syscall numbers, while wrapper definitions may call the shared PRE/POST helper routines. Clone wrappers eventually dispatch to an architecture-specific `do_syscall_clone_*` helper to create a kernel thread and enter `ML_(start_thread_NORETURN)`.

## Dependencies
It includes `pub_core_basics.h` and `priv_types_n_macros.h`. It depends on Linux syscall-number headers, `ThreadArchState`, `vki_modify_ldt_t`, and architecture macros for selecting clone helper implementations.

## Integration Points
This header integrates Linux syscall wrapper implementations with architecture syscall tables, clone assembly/C helpers, ptrace register-set support, x86 TLS/LDT setup, and socket/IPC multiplexor handling. It also complements `m_syscall.c`, which performs Valgrind-owned Linux syscalls and normalizes Linux error returns.

## Risks
Linux syscall coverage changes quickly; stale declarations or missing table entries can leave new syscalls unwrapped. Multiplexed socket/IPC helpers must match both direct and multiplexed argument layouts. Clone helper signatures vary by architecture and are sensitive to child/parent TID and TLS argument order.

## Test/Build Signals
Build signals include all Linux architecture builds resolving wrapper and clone helper symbols. Runtime tests should cover clone/thread creation, futex and robust-list behavior, socket/IPC direct and multiplexed paths, time64 wrappers on 32-bit targets, and recently added syscalls with `ENOSYS` fallback behavior where unsupported by the host kernel.
