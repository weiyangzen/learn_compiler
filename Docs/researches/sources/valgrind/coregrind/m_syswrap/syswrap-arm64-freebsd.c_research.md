# Research: sources/valgrind/coregrind/m_syswrap/syswrap-arm64-freebsd.c

## Purpose
This file implements ARM64 FreeBSD-specific syscall wrappers and thread-start support for Valgrind. It is a newer FreeBSD port file that mirrors much of the AMD64 FreeBSD wrapper surface while translating FreeBSD contexts into ARM64 VEX state and handling ARM64 TLS/thread startup details.

## Important APIs/Data Structures
Important exports include `ML_(call_on_new_stack_0_1)` and `VG_(cleanup_thread)`. Wrapper macros use `DEFN_PRE_TEMPLATE(freebsd, name)` and `DEFN_POST_TEMPLATE(freebsd, name)`. Important wrappers include `sys_sysarch`, `sys_brk`, `sys_clock_getcpuclockid2`, `sys_rfork`, `sys_preadv`, `sys_pwritev`, `sys_sendfile`, `sys_sigreturn`, `sys_getcontext`, `sys_setcontext`, `sys_swapcontext`, `sys_thr_new`, `sys_pread`, `sys_pwrite`, `sys_mmap`, `sys_lseek`, CPU set/domain syscalls, `sys_wait6`, `sys_procctl`, `sys_mknodat`, `sys_kexec_load`, and `sys_fake_sigreturn`. `restore_mcontext` and `fill_mcontext` map `struct vki_mcontext` to `VexGuestARM64State`.

## Control Flow
The stack-switch assembly sets `sp`, preserves the target in `x9`, clears most general registers, initializes `x29`, and branches to `x9`. Most wrappers annotate inputs and outputs using `PRE_REG_READ*`, `PRE_MEM_*`, and `POST_MEM_WRITE`. Context wrappers emulate `getcontext`, `setcontext`, and `swapcontext` by copying ARM64 general registers, PC, SP, LR, and NZCV carry state to or from `ucontext_t`, then suppressing normal result writeback where control flow changes. `sys_thr_new` allocates a child `ThreadState`, copies parent state, sets child return registers, installs `guest_TPIDR_EL0`, registers the stack, redirects the kernel start to `ML_(start_thread_NORETURN)`, performs real `thr_new`, and cleans up or yields.

## Dependencies
The file depends on core address-space, thread, stack, scheduler, signal, syscall, machine, and tool interfaces, plus FreeBSD/generic wrapper declarations and `vki` syscall structures. It uses VEX ARM64 NZCV helpers, `VG_(register_stack)`, `VG_(do_syscall2)`, `ML_(generic_PRE_sys_mmap)`, and FreeBSD-specific `vki_*` structures.

## Integration Points
These wrappers integrate with the FreeBSD syscall table for ARM64 elsewhere in the platform. Thread creation notifies tools with `VG_TRACK(pre_thread_ll_create/exit)` and coordinates with the scheduler through `SfYieldAfter`. Memory annotations support Memcheck-like tools, and signal return integrates with `VG_(sigframe_destroy)`.

## Risks
The file notes ARM64 floating-point context support is still TODO in `fill_mcontext`, so context syscalls may not preserve full FP/SIMD state. `call_on_new_stack_0_1` intentionally leaves `x9` nonzero to branch to the function. `sys_fake_sigreturn` uses `VG_(mk_SysRes_amd64_freebsd)` even in ARM64 code, which may be a shared FreeBSD result helper but is naming-risky and worth careful validation. Some printed names contain typos such as `posix_faadvise` and `sys_cpuget_getdomain`.

## Test/Build Signals
Build signals include ARM64 FreeBSD compilation across supported FreeBSD 13.3, 14.0, and 15.0-era headers. Runtime signals should include `thr_new` thread creation, TLS setup through `TPIDR_EL0`, get/set/swap context including NZCV carry, vector I/O annotations, CPU affinity/domain syscalls, signal return, and mmap/lseek/pread/pwrite wrappers.
