# Research: sources/valgrind/coregrind/m_syswrap/syswrap-mips32-linux.c

## Purpose

This file supplies the MIPS32 Linux implementation of Valgrind's platform-specific syscall layer. It defines MIPS32 clone trampolines, TLS setup, MIPS-specific `mmap` handling, architecture-specific PRE/POST wrappers, and the MIPS32 Linux syscall dispatch table consumed by `syswrap-main.c`.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)` is inline MIPS assembly that switches to a new stack, clears most integer registers, and jumps to a function with one argument.
- `do_syscall_clone_mips_linux` is assembly used by the generic Linux clone wrapper for clone's return-twice behavior.
- `VG_(cleanup_thread)` is the architecture cleanup hook; it is empty for MIPS32.
- `sys_set_tls(ThreadId tid, Addr tlsptr)` stores TLS in `VG_(threads)[tid].arch.vex.guest_ULR`.
- `mips_PRE_sys_mmap(...)` implements MIPS32-aware mmap validation, address-space advisory allocation, kernel mapping, and notifications.
- `notify_core_of_mmap` and `notify_tool_of_mmap` update Valgrind's address-space manager, discard translations, load debuginfo, and notify tools of new memory.
- Custom wrappers include `sys_mmap`, `sys_mmap2`, `sys_ptrace`, `sys_stat64`, `sys_lstat64`, `sys_fstat64`, `sys_fstatat64`, `sys_fadvise64`, `sys_sigreturn`, `sys_rt_sigreturn`, `sys_set_thread_area`, `sys_cacheflush`, `sys_pipe`, `sys_prctl`, and `sys_sync_file_range`.
- `syscall_main_table[]` maps Linux MIPS32 syscall numbers to generic (`GEN*`), Linux (`LIN*`), or platform (`PLA*`) wrappers.
- `ML_(get_linux_syscall_entry)(UInt sysno)` returns a table entry or `NULL` for unhandled syscalls.

## Control Flow

Clone support enters `do_syscall_clone_mips_linux` with libc-style clone arguments, builds a child stack containing the target function and argument, rearranges arguments into the kernel MIPS clone ABI, performs `syscall`, and branches between parent/error return and child function execution followed by `exit`.

`sys_mmap` and `sys_mmap2` validate register reads, convert the `mmap2` page offset into bytes, and call `mips_PRE_sys_mmap`. That helper rejects zero lengths and misaligned addresses/offsets, asks the address-space manager for an advisory address using `MapRequest`, aligns shared non-fixed mappings to `VKI_SHMLBA` when needed, calls `VG_(am_do_mmap_NO_NOTIFY)` with `MAP_FIXED`, optionally retries hinted mappings as anonymous-any-placement requests, then notifies core, debuginfo, and tools on success.

Signal-return wrappers destroy the saved signal frame, set `SfNoWriteResult`, synthesize a success status, and request post-syscall signal polling. `sys_cacheflush` discards translations for the requested address range and completes in Valgrind without entering the kernel. `sys_pipe` marks the user fd array writable before the call and, after success, validates both returned fds, closes them and fails with `EMFILE` if disallowed, or records them when fd tracking is active.

`sys_prctl` handles MIPS FP mode locally for `PR_SET_FP_MODE` and `PR_GET_FP_MODE`. It validates requested FR/FRE bits against VEX hardware capabilities, propagates CP0 status/config changes across live threads, discards translations, and otherwise delegates to the Linux generic `sys_prctl`.

The syscall table is indexed directly by `sysno`; `ML_(get_linux_syscall_entry)` only returns entries inside the array with a non-null `before` callback.

## Dependencies

This file depends on core headers for VEX guest state, thread state, address-space management, debuginfo, syscall wrapper macros, Linux generic wrappers, signal frames, translation invalidation, fd tracking, and machine capabilities. Its wrapper entries rely heavily on macros from `priv_types_n_macros.h`, `priv_syswrap-generic.h`, and `priv_syswrap-linux.h`.

It integrates with `syswrap-main.c` through the `VGP_mips32_linux` branches for argument layout, status conversion, status writeback, and syscall restart. It also relies on Linux syscall constants from `pub_core_vkiscnums.h` and MIPS ABI constants such as CP0 FP mode bits and `VKI_SHMLBA`.

## Integration Points

The exported `ML_(get_linux_syscall_entry)` is the main dispatch hook for `get_syscall_entry()` in `syswrap-main.c`. Platform table entries marked `PLAX_` or `PLAXY` bind syscall numbers to wrappers in this file; `GEN*` and `LIN*` entries bind to generic and Linux wrapper implementations elsewhere.

The MIPS32 ABI split between register and stack arguments must match `syswrap-main.c`: syscall number in `v0`, first four args in `a0`-`a3`, later args on the stack, and special shifting for `__NR_syscall`. Wrappers for 64-bit quantities use `MERGE64(ARG3,ARG4)` and similar macros because 32-bit registers carry halves of 64-bit values.

Clone integration depends on the exact assembly symbol `do_syscall_clone_mips_linux` expected by the Linux clone wrapper declarations. TLS integration is through `sys_set_tls` and the `set_thread_area` table entry. Memory mapping integration updates the address-space manager before tool memory notifications, matching the ordering required by the main syscall layer.

## Risks

- The clone assembly manually saves registers, reshapes stacks, and uses hard-coded stack offsets; ABI drift or argument-order mistakes would affect thread creation severely.
- MIPS32 stack-passed syscall arguments and the `__NR_syscall` special case make argument canonicalization fragile.
- `mips_PRE_sys_mmap` forces advisory mappings through `MAP_FIXED`; mistakes in address-space advice or `SHMLBA` adjustment can corrupt Valgrind's view of client memory.
- `sys_prctl(PR_SET_FP_MODE)` mutates all non-empty threads and discards a broad translation range. Incomplete propagation would leave translated code inconsistent with FP mode.
- `sys_cacheflush` completes locally without a kernel call, so its semantics are intentionally reduced to translation invalidation.
- The syscall table contains sparse/commented entries and duplicate historical inotify comments; adding new syscalls requires preserving numeric alignment with MIPS32 syscall numbers.

## Test and Build Signals

Build signals include successful compilation under `VGP_mips32_linux`, resolution of clone assembly symbols, and no macro/type errors for MIPS-specific `PRE`/`POST` templates. Runtime signals should cover clone/thread startup, `set_thread_area`, `mmap`/`mmap2` with fixed, hinted, shared, and invalid inputs, signal return, cache flush invalidation, pipe fd filtering, ptrace read/write annotations, and FP-mode `prctl`.

The syscall table should be checked by running representative MIPS32 Linux programs that touch older 32-bit ABIs (`stat64`, `fstatat64`, `fadvise64`, `sync_file_range`) and newer entries (`openat2`, `io_uring_*`, `landlock_*`, `statmount`, `listmount`, `mseal`, file attribute syscalls). Missing table entries surface as unhandled syscall warnings from the shared main driver.
