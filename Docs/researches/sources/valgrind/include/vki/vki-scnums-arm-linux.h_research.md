# Research: sources/valgrind/include/vki/vki-scnums-arm-linux.h

## Purpose

`vki-scnums-arm-linux.h` defines ARM Linux syscall numbers for Valgrind. It maps ARM EABI/OABI-era `__NR_*` names to numeric syscall IDs and includes ARM-private syscall numbers used for breakpoint, cache flush, user mode selection, and TLS setup.

## Important APIs and Data Structures

- Core syscall macros include `__NR_restart_syscall`, `__NR_exit`, `__NR_fork`, `__NR_read`, `__NR_write`, `__NR_open`, `__NR_close`, `__NR_execve`, `__NR_mmap`, `__NR_munmap`, `__NR_clone`, and `__NR_sigreturn`.
- Legacy gaps are preserved as comments for removed historical syscalls, keeping visible numbering alignment.
- Modern Linux additions include macros such as `__NR_prlimit64`, `__NR_clock_adjtime`, `__NR_syncfs`, `__NR_sendmmsg`, `__NR_setns`, `__NR_process_vm_readv`, `__NR_process_vm_writev`, `__NR_seccomp`, `__NR_getrandom`, `__NR_bpf`, `__NR_execveat`, `__NR_statx`, `__NR_rseq`, and `__NR_futex_waitv`.
- ARM-private macros are based at `__NR_ARM_BASE` and include `__NR_ARM_breakpoint`, `__NR_ARM_cacheflush`, `__NR_ARM_usr26`, `__NR_ARM_usr32`, and `__NR_ARM_set_tls`.
- No data structures are declared.

## Control Flow

The file is an include-guarded macro table under `__VKI_SCNUMS_ARM_LINUX_H`. There is no runtime flow; the ARM syscall dispatcher uses these numeric constants elsewhere to choose handlers.

## Dependencies

The numbers are sourced from Linux ARM syscall tables. Consumers must use them with the ARM Linux ABI expected by Valgrind, and must treat ARM-private syscall numbers separately from normal Linux syscall table entries.

## Integration Points

This table feeds Valgrind's ARM syscall wrapping, syscall name reporting, signal-return recognition, TLS setup handling, cache flush handling, and dispatch for file, process, memory, IPC, socket, security, and modern Linux syscalls.

## Risks

ARM has ABI history and private syscall ranges that differ from other 32-bit Linux targets. Misnumbering `__NR_ARM_cacheflush` or `__NR_ARM_set_tls` can break instruction-cache coherency and thread-local storage setup. Preserved historical holes are part of the ABI and should not be compacted.

## Test and Build Signals

Build signals include successful ARM target compilation and complete syscall wrapper references. Runtime signals include syscall dispatch tests for basic file/process calls, signal return, `set_tls`, cache flush, and newer calls such as `statx`, `rseq`, and `futex_waitv`.
