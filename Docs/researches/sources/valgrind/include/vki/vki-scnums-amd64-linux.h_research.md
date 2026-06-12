# Research: sources/valgrind/include/vki/vki-scnums-amd64-linux.h

## Purpose

`vki-scnums-amd64-linux.h` is Valgrind's AMD64 Linux syscall-number table. It maps `__NR_*` syscall names to the x86-64 kernel syscall ABI numbers used by Valgrind's syscall dispatcher and wrappers.

## Important APIs and Data Structures

- Basic process and file macros include `__NR_read`, `__NR_write`, `__NR_open`, `__NR_close`, `__NR_stat`, `__NR_fstat`, `__NR_lstat`, `__NR_mmap`, `__NR_brk`, `__NR_clone`, `__NR_execve`, `__NR_exit`, and `__NR_wait4`.
- Signal macros include `__NR_rt_sigaction`, `__NR_rt_sigprocmask`, `__NR_rt_sigreturn`, `__NR_rt_sigpending`, and `__NR_rt_sigtimedwait`.
- IPC, socket, filesystem, and memory macros cover System V IPC calls, socket operations, `fcntl`, `ioctl`, `getdents`, `mprotect`, `mremap`, `madvise`, and many extended Linux syscalls.
- Newer additions near the end include `__NR_statx`, `__NR_io_pgetevents`, `__NR_rseq`, and `__NR_futex_waitv`.
- The file is a macro table and defines no structs.

## Control Flow

The header is guarded by `__VKI_SCNUMS_AMD64_LINUX_H` and provides only preprocessor constants. Runtime dispatch happens elsewhere when these numbers are matched against guest syscall requests.

## Dependencies

The values are derived from the Linux x86-64 syscall table. The header depends on consumers using the AMD64 Linux syscall ABI, not the i386 compat table or x32 numbering.

## Integration Points

Valgrind's AMD64 syscall layer uses these macros to select wrappers, name syscalls in diagnostics, and decide argument decoding conventions. The table connects to wrappers for files, memory mapping, signals, sockets, IPC, process control, seccomp, BPF, rseq, and futex operations.

## Risks

Syscall numbers are ABI identifiers; a wrong value dispatches to the wrong wrapper even if the wrapper implementation is correct. AMD64 also has related but distinct x86 compat and x32 ABIs, so sharing this table outside native AMD64 Linux would be unsafe.

## Test and Build Signals

Build signals include successful AMD64 target compilation and no missing `__NR_*` references in syscall wrapper tables. Runtime signals include syscall smoke tests for common file/process/memory calls and targeted coverage for newer entries such as `statx`, `rseq`, and `futex_waitv`.
