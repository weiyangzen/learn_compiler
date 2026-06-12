# Research: sources/valgrind/include/vki/vki-scnums-x86-linux.h

## Purpose

`vki-scnums-x86-linux.h` defines Linux syscall numbers for 32-bit x86 guests. It provides Valgrind's x86 Linux syscall dispatcher with the i386 syscall table, including legacy multiplexed entries and newer direct syscalls.

## Important APIs/Data Structures

- The file exports a flat `__NR_*` macro table for i386 Linux.
- Legacy entries include old stat variants, `socketcall`, `ipc`, `mmap`, `mmap2`, `olduname`, `vm86old`, and module/sysfs-era calls.
- Modern entries include `openat`, `fstatat64`, direct socket syscalls, `statx`, `rseq`, time64 syscalls, pidfd, io_uring, `clone3`, `openat2`, Landlock, `process_mrelease`, `futex_waitv`, and recent mount/LSM/file attribute syscalls.

## Control Flow

There is no runtime logic. The include guard wraps a complete i386 syscall-number table that downstream code uses in compile-time switch statements and wrapper-table definitions.

## Dependencies

The values are derived from the Linux i386 syscall table. The file depends on the build selecting it for 32-bit x86 Linux guests and on separate `vki` type headers describing the i386 ABI structures used by wrappers.

## Integration Points

x86 Linux syscall interception uses these constants to decode `int 0x80` and related guest syscall paths. Generic Linux wrappers can reference common `__NR_*` names while this file supplies i386-specific numbers. Legacy multiplexers such as `socketcall` and `ipc` integrate with special wrapper logic that decodes subcalls.

## Risks

i386 has a dense historical table with many obsolete or multiplexed syscalls, so wrapper behavior can be more complex than the numeric definition suggests. Confusing `mmap` with `mmap2`, old stat with stat64, or time32 with time64 can break argument decoding. New high-numbered syscalls may be recognized numerically before Valgrind has full semantic support.

## Test/Build Signals

Build signals include successful x86 Linux target compilation and no unresolved syscall-number macros in x86 wrapper code. Runtime signals include correct execution of 32-bit Linux programs that use `socketcall`, `ipc`, `mmap2`, stat64 paths, signal syscalls, `openat`, `statx`, time64 calls, and modern syscalls such as `clone3` or `futex_waitv`.
