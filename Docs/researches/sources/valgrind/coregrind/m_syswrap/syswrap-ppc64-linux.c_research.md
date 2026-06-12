# Research: sources/valgrind/coregrind/m_syswrap/syswrap-ppc64-linux.c

## Purpose

This file implements Valgrind's PowerPC 64-bit Linux syscall wrapper layer for both big-endian and little-endian ppc64 builds. It is compiled under `VGP_ppc64be_linux` or `VGP_ppc64le_linux` and adapts ppc64 ABI details to coregrind's generic syscall interception model. It supplies ppc64-specific stack-switch and clone assembly, local wrappers for ABI-sensitive syscalls, and the ppc64 syscall dispatch table.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)(Addr stack, Addr retaddr, void (*f_desc)(Word), Word arg1)` switches stacks and jumps to a function on the new stack. On ppc64 big-endian ELFv1, function pointers are descriptors and the assembly loads the code address from the descriptor. On ppc64 little-endian ELFv2, the function pointer is used directly with local-entry TOC setup where needed.
- `do_syscall_clone_ppc64_linux` is the ppc64 clone helper. It prepares the child stack, arranges kernel syscall registers, preserves the start function and argument, executes `sc`, and handles the child path by calling the start routine and then exiting.
- `VG_(cleanup_thread)(ThreadArchState* arch)` is a no-op placeholder for the platform cleanup contract.
- Local wrappers are declared for `sys_mmap`, `sys_rt_sigreturn`, `sys_fadvise64`, and `sys_ptrace`.
- `syscall_table[]` maps ppc64 syscall numbers to generic (`GENX_`, `GENXY`), Linux (`LINX_`, `LINXY`), or ppc64-local (`PLAX_`, `PLAXY`) wrappers.
- `ML_(get_linux_syscall_entry)(UInt sysno)` indexes the table and returns the matching `SyscallTableEntry` only when a wrapper is present.

## Control Flow

The clone path is split by endian and ABI. Big-endian ppc64 emits OPD function descriptors and converts descriptor pointers into actual function addresses before branching. Little-endian ppc64 emits ELFv2 local-entry setup. Both clone implementations align the child stack to 16 bytes, create a 32-byte child frame, move `flags`, `child_stack`, `parent_tid`, TLS from `r13`, and `child_tid` into the Linux syscall argument registers, then execute `sc`. The returned condition register is packed into the high half of the returned word while the syscall return value occupies the low half. A zero return selects the child branch, which calls the thread start function and exits; nonzero return goes back to the parent/error path.

Syscall dispatch uses `ML_(get_linux_syscall_entry)` to select the table entry. `sys_mmap` delegates to `ML_(generic_PRE_sys_mmap)` with a byte offset. `sys_fadvise64` exists because this ppc64 ABI's argument profile cannot use the shared `LINX_` version directly. `sys_rt_sigreturn` restores the Valgrind signal frame, suppresses normal result write-back, and asks the scheduler to poll for signals. `sys_ptrace` annotates memory for peek, event message, siginfo, and regset operations and calls Linux shared helpers for TRACEME and regset handling.

## Dependencies

The file includes the common Valgrind public core headers for basic types, virtual-kernel interface definitions, thread state, address-space management, signals, syscall dispatch, and tool interfaces. Private dependencies are `priv_types_n_macros.h`, `priv_syswrap-generic.h`, `priv_syswrap-linux.h`, and `priv_syswrap-main.h`. The wrappers call shared helpers such as `ML_(generic_PRE_sys_mmap)`, `ML_(linux_PRE_getregset)`, `ML_(linux_PRE_setregset)`, `ML_(linux_POST_getregset)`, `ML_(linux_POST_traceme)`, and `VG_(sigframe_destroy)`.

## Integration Points

`ML_(call_on_new_stack_0_1)` and `do_syscall_clone_ppc64_linux` integrate with Valgrind's thread creation path. `ML_(get_linux_syscall_entry)` is the runtime syscall lookup entry point for the ppc64 target. The syscall table ties ppc64 Linux syscall numbers to wrappers shared with generic coregrind, wrappers from the Linux layer, and local wrappers where the ABI requires custom handling. The file also integrates with both ppc64 endian variants, so assembly symbol naming, OPD descriptors, TOC setup, and `_CALL_ELF` behavior are part of its platform contract.

## Risks

- The big-endian ELFv1 descriptor path and little-endian ELFv2 local-entry path differ materially; a fix for one ABI can easily break the other.
- The clone helper packs condition-register state and syscall result into one return value. Incorrect packing would break error detection by the caller.
- TLS is passed from `r13`; any ABI or runtime assumption change around thread pointer placement would affect cloned threads.
- `sys_ptrace` intentionally does not treat `ARG3` as a local pointer except through regset helpers. Expanding ptrace support without preserving that distinction can introduce false memory errors or missed checks.
- `sys_rt_sigreturn` has comments noting absent ppc64 guest-state fixups analogous to x86, so signal-return diagnostics and restart state are sensitive areas.
- The syscall table must remain numerically aligned with ppc64 Linux syscall numbers; missing placeholders can shift later entries.

## Test and Build Signals

Build signals should cover both `VGP_ppc64be_linux` and `VGP_ppc64le_linux`, because the assembly has separate descriptor, symbol, and TOC paths. Runtime signals include clone/thread creation tests, TLS-sensitive pthread tests, mmap mapping tests, fadvise64 argument decoding tests, signal delivery and rt-sigreturn tests, and ptrace tests for peek, siginfo, TRACEME, GETREGSET, and SETREGSET. Table-maintenance checks should exercise recent syscall entries near the tail, including Landlock, futex_waitv, cachestat, fchmodat2, statmount/listmount, LSM attributes, mseal, and file attribute syscalls.
