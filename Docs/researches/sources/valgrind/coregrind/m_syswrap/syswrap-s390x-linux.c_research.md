# Research: sources/valgrind/coregrind/m_syswrap/syswrap-s390x-linux.c

## Purpose

This file implements the IBM s390x Linux syscall wrapper layer for Valgrind. It is compiled only when `VGP_s390x_linux` is defined and adapts s390x ABI details to coregrind's syscall interception framework. It supplies stack-switch and clone assembly, s390x-specific wrappers for ptrace, mmap, signal return, rt signal return, and fadvise64, plus the s390x syscall dispatch table.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)(Addr stack, Addr retaddr, void (*f)(Word), Word arg1)` is implemented in s390x assembly. It moves the stack to `r15`, return address to `r14`, first argument to `r2`, clears most general-purpose registers, and branches to the target function in `r4`.
- `do_syscall_clone_s390x_linux` is the clone syscall assembly helper. It receives syscall arguments in s390x registers, loads the child start function and argument from the parent stack, creates a child frame, performs `svc __NR_clone`, and runs the child start function on zero return.
- `VG_(cleanup_thread)(ThreadArchState* arch)` is a no-op with a note that descriptor-table cleanup is only used on x86.
- Local wrappers are declared for `sys_ptrace`, `sys_mmap`, `sys_sigreturn`, `sys_rt_sigreturn`, and `sys_fadvise64`.
- `vki_ptrace_area` is used for s390x `PTRACE_PEEKUSR_AREA` and `PTRACE_POKEUSR_AREA`, where `ARG3` points to a structure that contains kernel address, process address, and length fields.
- `syscall_table[]` maps s390x syscall numbers to `SyscallTableEntry` values, including explicit `sys_ni_syscall` placeholders for kernel-unimplemented or unavailable numbers.
- `ML_(get_linux_syscall_entry)(UInt sysno)` performs contiguous table lookup and returns `NULL` for missing wrappers or out-of-range syscall numbers.

## Control Flow

The clone helper loads the start function from `160(r15)` and the argument from `168(r15)`, subtracts 160 bytes from the child stack, and invokes `svc __NR_clone` with syscall parameters already in `r2` through `r6`. A nonzero return branches back to the parent/error return path. A zero return moves the saved argument into `r2`, calls the saved function with `basr`, and exits through `svc __NR_exit`.

`sys_ptrace` has the most complex local wrapper flow. Common peek requests mark `ARG4` as a write target. Event message and siginfo requests mark their output or input buffers. s390x-specific PEEKUSR_AREA and POKEUSR_AREA first read fields from the `vki_ptrace_area` structure at `ARG3`, then mark the pointed-to process buffer as written or read according to request direction. Regset requests delegate to shared Linux helpers. The POST wrapper mirrors successful output effects, including writing the PEEKUSR_AREA process buffer.

`sys_mmap` follows the s390x old-mmap ABI, where `ARG1` points to a six-word argument block. The wrapper reads that block, extracts start, length, protection, flags, fd, and offset, then delegates to `ML_(generic_PRE_sys_mmap)`. The signal-return wrappers validate the running thread, call `ML_(fixup_guest_state_to_restart_syscall)` so diagnostic instruction address state is useful, destroy the appropriate signal frame, suppress normal result write-back, synthesize success, and request signal polling. `sys_fadvise64` uses a local signature because the shared Linux wrapper is not suitable for this 64-bit ABI.

## Dependencies

The file depends on Valgrind public core headers for basics, VKI definitions, syscall constants, thread state, address-space management, debug logging, libc helpers, allocation, options, scheduler, signal frames, signals, syscall dispatch, and tool interfaces. Private includes are `priv_types_n_macros.h`, `priv_syswrap-generic.h`, `priv_syswrap-linux.h`, `priv_syswrap-linux-variants.h`, and `priv_syswrap-main.h`. Key external functions include `ML_(generic_PRE_sys_mmap)`, `ML_(fixup_guest_state_to_restart_syscall)`, `ML_(linux_PRE_getregset)`, `ML_(linux_PRE_setregset)`, `ML_(linux_POST_getregset)`, `ML_(linux_POST_traceme)`, and `VG_(sigframe_destroy)`.

## Integration Points

`ML_(call_on_new_stack_0_1)` and `do_syscall_clone_s390x_linux` integrate with Valgrind's thread creation path. `ML_(get_linux_syscall_entry)` integrates the table with the core syscall dispatcher. The syscall table maps the historical s390x syscall layout, including gaps and 31-bit-only numbers represented as `sys_ni_syscall`, to the generic and Linux wrapper sets. Local `PLAX_` and `PLAXY` entries are used for ptrace, old mmap, signal return, rt signal return, and fadvise64 where the s390x ABI needs custom handling.

## Risks

- The clone helper relies on stack offsets `160(r15)` and `168(r15)` for the start function and argument; changes in the caller-side frame contract would break child startup.
- `sys_mmap` dereferences a user-provided six-word argument block after marking it readable. Any mismatch with the kernel's old-mmap structure layout would produce incorrect mapping arguments.
- s390x ptrace area handling reads fields from `ARG3` and then uses the embedded process address and length. Bad or partially invalid structures can complicate error reporting and memory annotation behavior.
- Signal-return wrappers perform restart-state fixup before destroying frames; regressions can affect both actual resumed execution and diagnostic quality.
- The table contains many explicit holes and historical comments. Missing a placeholder when adding or changing entries would shift the contiguous array indexing.
- Some comments show old or unusual syscall numbering details, so table maintenance needs direct comparison against the s390x Linux syscall list during upgrades.

## Test and Build Signals

Build coverage requires an s390x Linux target so the assembly, `svc` syscall constants, and s390x-specific ptrace structures compile. Runtime signals should include clone/thread tests, old-mmap argument-block tests, non-rt and rt signal-return tests, fadvise64 argument tests, and ptrace tests for peek, event message, siginfo, PEEKUSR_AREA, POKEUSR_AREA, TRACEME, GETREGSET, and SETREGSET. Dispatch-table tests should include early holes mapped to `sys_ni_syscall`, legacy entries such as old mmap and signal return, and modern tail entries including io_uring, Landlock, memfd_secret, futex_waitv, statmount/listmount, LSM attributes, mseal, and file attribute syscalls.
