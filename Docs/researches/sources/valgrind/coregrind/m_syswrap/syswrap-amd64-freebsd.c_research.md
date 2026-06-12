# Research: sources/valgrind/coregrind/m_syswrap/syswrap-amd64-freebsd.c

## Purpose
This file implements AMD64 FreeBSD-specific syscall wrappers and thread-start support for Valgrind. It handles FreeBSD ABI details that cannot be represented by generic wrappers, including `sysarch` TLS operations, context save/restore syscalls, `thr_new`, vector I/O annotations, and FreeBSD signal-return behavior.

## Important APIs/Data Structures
Important exports include `ML_(call_on_new_stack_0_1)` and `VG_(cleanup_thread)`. Wrapper definitions use `DEFN_PRE_TEMPLATE(freebsd, name)` and `DEFN_POST_TEMPLATE(freebsd, name)`. Key PRE/POST wrappers include `sys_sysarch`, `sys_clock_getcpuclockid2`, `sys_rfork`, `sys_preadv`, `sys_pwritev`, `sys_sendfile`, `sys_sigreturn`, `sys_getcontext`, `sys_setcontext`, `sys_swapcontext`, `sys_thr_new`, `sys_pread`, `sys_pwrite`, `sys_mmap`, `sys_lseek`, `sys_procctl`, `sys_kexec_load`, and `sys_fake_sigreturn`. Helper functions `restore_mcontext` and `fill_mcontext` translate between `struct vki_mcontext` and `VexGuestAMD64State`.

## Control Flow
The new-stack assembly sets `rsp`, pushes return target/function/argument, clears general registers, and transfers to the target. Wrappers typically declare register reads, annotate memory with `PRE_MEM_*`, optionally short-circuit kernel execution with `SET_STATUS_*`, and mark blocking operations with `SfMayBlock`. `sys_thr_new` allocates a child `ThreadState`, copies parent guest state, sets child return registers, installs TLS, registers the client stack, redirects the kernel thread start to `ML_(start_thread_NORETURN)`, performs the real `thr_new`, and either cleans up on failure or yields after success. Context wrappers emulate get/set/swap context in-process and use `SfNoWriteResult` to prevent wrapper-driver result overwrite.

## Dependencies
The file depends on core Valgrind thread, scheduler, signal, stack, syscall, address-space, machine, and tool interfaces, plus FreeBSD and generic wrapper declarations. It uses VEX AMD64 flag helpers, `VG_(do_syscall2)`, `VG_(register_stack)`, `ML_(generic_PRE_sys_mmap)`, `ML_(fd_allowed)`, and FreeBSD `vki_*` structures.

## Integration Points
These wrappers are reached from FreeBSD syscall table definitions elsewhere in the platform. They coordinate with the core scheduler for new threads, with tools via `VG_TRACK(pre_thread_ll_create/exit)`, and with memory checking tools through precise PRE/POST memory annotations.

## Risks
`sys_sysarch` emulates TLS base operations and must stay aligned with kernel ABI expectations. `restore_mcontext` only restores carry among flags, and FP state is largely not restored in context helpers. `sys_procctl` status cases fall through intentionally or accidentally into default handling after PRE/POST writes; this must be reviewed carefully before edits. `sys_fake_sigreturn` constructs an AMD64 FreeBSD `SysRes` and then suppresses result writeback, so ordering is delicate.

## Test/Build Signals
Build signals include AMD64 FreeBSD compilation and wrapper macro resolution. Runtime signals should include TLS `sysarch` set/get tests, `thr_new` thread creation and failure cleanup, `getcontext/setcontext/swapcontext`, vector I/O memory definedness, `procctl` data annotations, and signal-handler return behavior.
