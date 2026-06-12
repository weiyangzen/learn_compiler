# Research: sources/valgrind/coregrind/m_syswrap/syswrap-ppc32-linux.c

## Purpose

This file supplies the PowerPC 32-bit Linux syscall integration layer for Valgrind coregrind. It is compiled only when `VGP_ppc32_linux` is defined and bridges the ppc32 Linux ABI to Valgrind's generic syscall wrapper framework. Its responsibilities are architecture-specific thread creation helpers, local PRE/POST wrappers for syscalls whose argument layout or side effects differ on ppc32, and the ppc32 syscall-number-to-wrapper dispatch table exposed through `ML_(get_linux_syscall_entry)`.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)(Addr stack, Addr retaddr, void (*f)(Word), Word arg1)` is implemented in inline ppc assembly. It switches to a supplied stack, installs a return address, moves `arg1` into `r3`, clears general-purpose registers, and branches to `f`.
- `do_syscall_clone_ppc32_linux` is an assembly helper for `clone`. It reshapes the C helper calling convention into the kernel syscall convention, aligns and initializes the child stack, handles the child path by calling the provided function, and exits with that function's result.
- `VG_(cleanup_thread)(ThreadArchState* arch)` exists for the common platform contract but has no ppc32-specific cleanup work.
- `PRE` and `POST` are bound to `DEFN_PRE_TEMPLATE(ppc32_linux, name)` and `DEFN_POST_TEMPLATE(ppc32_linux, name)`. Local declarations cover `sys_mmap`, `sys_mmap2`, `sys_stat64`, `sys_lstat64`, `sys_fstatat64`, `sys_fstat64`, `sys_sigreturn`, `sys_rt_sigreturn`, `sys_sigsuspend`, `sys_spu_create`, and `sys_spu_run`.
- `syscall_table[]` is an array of `SyscallTableEntry` values. It mixes generic wrappers (`GENX_`, `GENXY`), Linux wrappers (`LINX_`, `LINXY`), and ppc32-local wrappers (`PLAX_`, `PLAXY`).
- `ML_(get_linux_syscall_entry)(UInt sysno)` indexes the contiguous table and returns `NULL` for holes or syscall numbers beyond the table.

## Control Flow

Thread creation starts in the common Linux clone wrapper, which calls `do_syscall_clone_ppc32_linux` for the actual ABI-specific syscall. The assembly helper preserves the start routine and argument, aligns the child stack to 16 bytes, creates a minimal stack frame, moves `flags`, `child_stack`, `parent_tid`, TLS, and `child_tid` into the kernel-expected registers, and executes `sc`. In the child return path, it switches to the prepared stack, invokes the start function, then performs `exit`; in the parent or error path it restores saved registers and returns the ppc32 Linux-encoded result.

Most syscall interception flows through `ML_(get_linux_syscall_entry)`. If the syscall number maps to an entry with a non-null `before` hook, coregrind invokes the PRE wrapper, optionally lets the kernel syscall run, then invokes the POST wrapper for successful write-back annotations. The local mmap wrappers delegate policy to `ML_(generic_PRE_sys_mmap)`, with `sys_mmap2` converting page-based offsets into bytes. The stat wrappers mark filename inputs and `struct vki_stat64` outputs. Signal return wrappers destroy the saved signal frame, suppress normal syscall result write-back with `SfNoWriteResult`, synthesize success, and request signal polling with `SfPollAfter`.

## Dependencies

The file depends on Valgrind core public headers for basic types, thread state, address-space management, scheduler integration, signal frame handling, syscall dispatch, and tool callbacks. It includes `priv_types_n_macros.h`, `priv_syswrap-generic.h`, `priv_syswrap-linux.h`, and `priv_syswrap-main.h` for wrapper macros and shared syscall declarations. Important cross-file calls include `ML_(generic_PRE_sys_mmap)`, `ML_(fd_at_check_allowed)`, `VG_(sigframe_destroy)`, `VG_(is_valid_tid)`, `VG_(is_running_thread)`, and the PRE/POST memory annotation macros.

## Integration Points

The exported symbols `ML_(call_on_new_stack_0_1)`, `do_syscall_clone_ppc32_linux`, `VG_(cleanup_thread)`, and `ML_(get_linux_syscall_entry)` are the main integration points with coregrind's scheduler and syscall machinery. The table integrates ppc32 syscall numbers from the Linux ppc ABI with Valgrind's generic and Linux-specific wrappers. Local entries are used where the ppc32 ABI differs, such as old `mmap`, `mmap2`, 32-bit stat-family structures, non-rt and rt signal returns, legacy `sigsuspend`, and Cell SPU syscalls.

## Risks

- The clone assembly is sensitive to ppc32 register conventions, stack alignment, TLS placement, and the kernel's return-twice semantics; small register mapping mistakes can corrupt parent or child execution.
- The `sys_mmap2` offset conversion multiplies by 4096; incorrect width handling would affect mappings beyond 32-bit byte offsets.
- The stat64 wrappers assume `struct vki_stat64` matches the kernel ABI for this architecture.
- The signal-return wrappers contain comments questioning whether ppc32 needs guest-state fixups similar to x86; regressions here would show up as bad post-signal instruction state or misleading diagnostics.
- `sys_spu_create` and `sys_spu_run` cover specialized Cell/SPU behavior, so they are likely less exercised by ordinary Linux tests.
- `ML_(get_linux_syscall_entry)` only supports the contiguous table range; any sparse syscall added beyond the array tail needs the table extended correctly.

## Test and Build Signals

Build coverage requires a ppc32 Linux Valgrind target so the `VGP_ppc32_linux` block, inline assembly, and syscall-number macros compile. Useful behavioral signals include clone/thread tests, mmap and mmap2 mapping tests with nonzero offsets, stat64/lstat64/fstatat64/fstat64 memory-definition checks, signal delivery and return tests, legacy sigsuspend tests, and syscall-table smoke tests for recent entries near the table tail such as Landlock, futex_waitv, cachestat, statmount/listmount, LSM attribute calls, mseal, and file attribute syscalls. SPU-specific wrappers need Cell/SPU-oriented coverage if that platform support is expected to remain reliable.
