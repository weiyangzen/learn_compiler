# Research: sources/valgrind/coregrind/m_syswrap/syswrap-riscv64-linux.c

## Purpose

This file provides the RISC-V 64-bit Linux syscall wrapper implementation for Valgrind. It is compiled only for `VGP_riscv64_linux` and connects the riscv64 Linux syscall ABI to coregrind's syscall interception framework. Compared with older architecture files, it is smaller and more direct: local wrappers are static, the table follows the modern generic Linux syscall numbering shape, and the file includes a riscv-specific instruction-cache flush wrapper that invalidates Valgrind translations.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)(Addr stack, Addr retaddr, void (*f)(Word), Word arg1)` is implemented in riscv64 assembly. It sets `sp`, installs `ra`, places `arg1` into `a0`, clears most integer registers, and jumps to the target function in `a2`.
- `do_syscall_clone_riscv64_linux` is the riscv64 clone assembly helper. It stores the start function and argument on the child stack, maps Valgrind helper arguments to the Linux `clone` syscall register ABI, executes `ecall`, and runs the child start routine on zero return.
- `VG_(cleanup_thread)(ThreadArchState* arch)` is explicitly empty because riscv64 has no architecture-specific cleanup in this file.
- Static PRE/POST wrappers are provided for `sys_ptrace`, `sys_rt_sigreturn`, `sys_mmap`, and `sys_riscv_flush_icache`.
- `syscall_main_table[]` is the riscv64 syscall dispatch table. It uses generic wrappers, Linux wrappers, and local wrappers through `PLAX_` and `PLAXY`.
- `ML_(get_linux_syscall_entry)(UInt sysno)` returns a table entry for syscall numbers inside the contiguous table when the `before` hook is present.

## Control Flow

Thread creation uses `do_syscall_clone_riscv64_linux`. The helper reserves 16 bytes on the child stack, saves the function pointer and function argument there, sets `a7` to `__NR_clone`, moves `flags`, `child_stack`, `parent_tid`, `tls_ptr`, and `child_tid` into `a0` through `a4`, and executes `ecall`. A nonzero return is the parent or error path and returns immediately. A zero return is the child path: it loads the saved function and argument from the child stack, calls the function with `jalr`, then exits via `__NR_exit`.

Regular syscall dispatch goes through `syscall_main_table[]`. `sys_ptrace` annotates local buffers for peek, event message, siginfo, and regset requests; unknown requests emit a warning and optionally a stack trace when verbosity is high. `sys_rt_sigreturn` validates the running thread, destroys the rt signal frame, marks the syscall as having no guest result write-back, and asks for signal polling. `sys_mmap` delegates to `ML_(generic_PRE_sys_mmap)`. `sys_riscv_flush_icache` does not call the kernel; it discards Valgrind translations over the requested address range and returns success.

## Dependencies

The file includes core headers for assertions, printing, options, signal frames, stack traces, syscall dispatch, thread state, tool interface, translation table management, and VKI syscall constants. Private dependencies are `priv_syswrap-generic.h`, `priv_syswrap-linux.h`, and `priv_types_n_macros.h`. Notable external calls include `VG_(discard_translations)`, `VG_(sigframe_destroy)`, `VG_(get_and_pp_StackTrace)`, `ML_(generic_PRE_sys_mmap)`, `ML_(linux_PRE_getregset)`, `ML_(linux_PRE_setregset)`, `ML_(linux_POST_getregset)`, and `ML_(linux_POST_traceme)`.

## Integration Points

`ML_(call_on_new_stack_0_1)` and `do_syscall_clone_riscv64_linux` are consumed by Valgrind's Linux threading support. `ML_(get_linux_syscall_entry)` is the architecture's syscall lookup hook. The riscv64 table integrates the architecture into the generic Linux syscall family, including newer calls such as io_uring, openat2, Landlock, memfd_secret, futex_waitv, statmount/listmount, LSM attributes, mseal, and file attribute syscalls. `sys_riscv_flush_icache` integrates Linux's riscv-specific cache-management syscall with Valgrind's translation invalidation machinery.

## Risks

- The clone helper assumes the kernel preserves the child stack pointer as prepared and that the saved function and argument can be recovered from `sp`; mistakes here would fail only in child execution.
- `sys_riscv_flush_icache` computes the invalidation length as `end - start`. If callers pass an invalid range, unsigned underflow could request a huge discard span.
- Unknown ptrace requests produce warnings but otherwise proceed without detailed memory annotations, which may miss some request-specific buffer effects.
- The static wrappers reduce external symbol exposure but require all table references to stay in the same translation unit.
- The table is contiguous-indexed; syscall-number gaps must be represented correctly or later entries would be unreachable or misindexed.

## Test and Build Signals

Build coverage requires a riscv64 Valgrind target with the inline assembly accepted by the toolchain. Runtime signals include clone/pthread tests, mmap tests, signal delivery and rt-sigreturn tests, ptrace tests for TRACEME, peek, siginfo, and regset requests, and direct `riscv_flush_icache` tests that confirm translated code is invalidated after code modification. Table smoke tests should include both low-number generic Linux syscalls and newer high-number entries near 425 through 469.
