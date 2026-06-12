# Research: sources/valgrind/coregrind/m_syswrap/syswrap-nanomips-linux.c

## Purpose

This file implements Valgrind's nanoMIPS Linux syscall wrapper layer. It provides nanoMIPS-specific clone and stack-switch assembly, TLS setup, mmap handling, selected architecture wrappers, and a nanoMIPS syscall table. Although it uses `VexGuestMIPS32State`, its syscall ABI differs from classic MIPS32 by using register arguments through `a7` and returning through `a0`.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)` is nanoMIPS assembly that switches stacks, sets up one argument, clears integer registers, and jumps with `jrc`.
- `do_syscall_clone_nanomips_linux` is nanoMIPS assembly for clone's return-twice behavior using `syscall[32]`.
- `VG_(cleanup_thread)` is empty for nanoMIPS.
- `sys_set_tls(ThreadId tid, Addr tlsptr)` writes TLS to `guest_ULR`.
- `nanomips_PRE_sys_mmap(...)` validates and executes `mmap2`-style mappings using Valgrind address-space advice and notifications.
- `notify_core_of_mmap` and `notify_tool_of_mmap` notify aspacem, translation cache, debuginfo, and tools after successful mappings.
- Custom wrappers include `sys_mmap2`, `sys_ptrace`, `sys_rt_sigreturn`, `sys_set_thread_area`, `sys_unshare`, `sys_reboot`, and `sys_sethostname`.
- `syscall_main_table[]` maps nanoMIPS Linux syscall numbers to wrapper entries.
- `ML_(get_linux_syscall_entry)(UInt sysno)` returns table entries to the shared dispatcher.

## Control Flow

The stack-switch helper receives stack, return address, function, and argument in nanoMIPS registers, moves them into `$sp`, `$ra`, `$t9`, and `$a0`, clears the remaining general-purpose registers, and jumps to the target with `jrc`.

The clone helper saves return/frame/global-pointer state, prepares the child stack with function and argument, moves clone flags, parent tid, and TLS into kernel ABI registers, puts `__NR_clone` in `$t4`, executes `syscall[32]`, and then either returns to the parent/error path or calls the child function and exits with `__NR_exit`.

`sys_mmap2` validates six register arguments, converts the page-unit offset to bytes, and delegates to `nanomips_PRE_sys_mmap`. The mmap helper rejects zero length and misaligned address/offset values, obtains an advisory address from aspacem, handles `VKI_SHMLBA` alignment for shared non-fixed mappings, calls `VG_(am_do_mmap_NO_NOTIFY)`, retries failed hints as any-address requests, and then notifies aspacem, debuginfo, and tools.

`sys_ptrace` annotates request-dependent input/output buffers for peek, event message, siginfo, setsiginfo, and getregset. `sys_rt_sigreturn` backs up the guest syscall PC, restores the signal frame, suppresses result writeback, and requests signal polling. `sys_reboot` marks the syscall as possibly blocking; `sys_unshare` and `sys_sethostname` only annotate register usage; `sys_set_thread_area` completes locally by storing TLS.

The syscall table is a direct array lookup by `sysno`, returning `NULL` for holes where the `before` callback is absent.

## Dependencies

The file uses Valgrind core headers for VEX state, syscall constants, wrapper macros, signal frames, address-space management, debuginfo, translation invalidation, thread state, and generic/Linux wrapper declarations. It depends on nanoMIPS assembler support for instructions such as `jrc`, `jalrc`, `bnezc`, and `syscall[32]`.

`syswrap-main.c` supplies nanoMIPS canonicalization under `VGP_nanomips_linux`: syscall number from `guest_r2`, arguments from `guest_r4` through `guest_r11`, status read from `guest_r4`, and result writeback to `guest_r4`. The main restart code also contains the nanoMIPS halfword inspection needed to back over 16-bit or 32-bit syscall encodings.

## Integration Points

The exported `ML_(get_linux_syscall_entry)` connects this table to the shared Linux syscall dispatcher. `PLAX_` and `PLAXY` entries bind nanoMIPS-specific wrappers, while `GEN*` and `LIN*` entries reuse shared wrappers.

The clone symbol `do_syscall_clone_nanomips_linux` is expected by generic clone handling for this platform. TLS is integrated through the `set_thread_area` wrapper and `guest_ULR`. mmap integration mirrors the MIPS32 helper but is named separately and entered only through `sys_mmap2`, matching the nanoMIPS table's lack of the older `sys_mmap` wrapper in this file.

nanoMIPS result and restart behavior is split across this file and `syswrap-main.c`: this file issues `syscall[32]` and manages wrapper tables, while the main file knows that successful or failed results live in `a0`/`guest_r4` and how to rewind over variable-length syscall encodings.

## Risks

- The source uses MIPS32 VEX structures for nanoMIPS. Any assumption copied from classic MIPS32, especially stack-passed arguments or `v0`/`a3` result conventions, would be wrong for nanoMIPS.
- Clone assembly is architecture-specific and compact; register save/restore or branch-condition errors would break thread creation.
- The mmap helper duplicates much of the MIPS32 logic. Divergence between the two helpers could create inconsistent mapping behavior across related targets.
- The syscall table appears compact and starts with modern generic-style syscall ordering; lookup correctness depends on `__NR_*` constants matching direct array indices in this build.
- `sys_rt_sigreturn` depends on the shared nanoMIPS restart logic correctly identifying the prior syscall instruction length.
- Some syscalls are explicitly absent or mapped to `sys_ni_syscall`; missing support will surface at runtime rather than through local code paths.

## Test and Build Signals

Build validation needs a `VGP_nanomips_linux` target with assembler support for nanoMIPS syntax and successful linkage of `do_syscall_clone_nanomips_linux`. Compile failures would likely indicate unsupported instructions, wrong register names, missing syscall constants, or wrapper table mismatches.

Runtime validation should exercise clone/thread startup, TLS setup, `mmap2` with fixed/hinted/shared mappings, ptrace buffer annotations, realtime signal return, reboot/unshare/sethostname wrappers, and representative table entries from file, signal, IPC, socket, memory, and recent Linux syscall groups. Because nanoMIPS has distinctive return and restart conventions, interrupted blocking syscalls and signal delivery are especially important signals.
