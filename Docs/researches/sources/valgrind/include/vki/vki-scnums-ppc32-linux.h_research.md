# Research: sources/valgrind/include/vki/vki-scnums-ppc32-linux.h

## Purpose

`vki-scnums-ppc32-linux.h` defines Linux syscall numbers for 32-bit PowerPC guests. It gives Valgrind's syscall dispatcher the PowerPC-specific numeric table while preserving the common `__NR_*` naming style used throughout the Linux port.

## Important APIs/Data Structures

- The file exports a flat table of `__NR_*` constants beginning with traditional Unix process, file, signal, and memory syscalls.
- It includes PowerPC-specific or historically notable names such as `__NR_switch_endian`.
- Modern entries cover `open_by_handle_at`, `clock_adjtime`, `syncfs`, process VM syscalls, `seccomp`, `getrandom`, `bpf`, `execveat`, `userfaultfd`, `membarrier`, `mlock2`, `copy_file_range`, `preadv2`, `pwritev2`, `kexec_file_load`, `statx`, protection keys, `rseq`, and `futex_waitv`.

## Control Flow

There is no runtime logic. The include guard prevents repeated definitions, and inclusion defines the ppc32 syscall-number table for compile-time use by wrapper code and dispatch tables.

## Dependencies

The numeric values come from Linux PowerPC UAPI syscall definitions. The header depends on the build selecting it for 32-bit PowerPC only and on the rest of Valgrind's Linux kernel-interface layer providing compatible data structure definitions for the syscall wrappers.

## Integration Points

PowerPC 32-bit syscall dispatchers include this header to match guest syscall numbers. Generic Linux syscall wrappers can share names with other architectures while relying on this file for architecture-specific numbers. PowerPC-specific wrappers may use constants such as `__NR_switch_endian` to route special cases.

## Risks

PowerPC keeps historical syscall numbering and architecture-specific entries, so copying numbers from another Linux architecture would be wrong. Some modern syscalls are listed without nearby generic shared definitions, making updates easy to miss. Wrapper code must handle 32-bit structure layouts and argument splitting even when syscall names match ppc64 or other architectures.

## Test/Build Signals

Build signals include successful ppc32 Linux target compilation and wrapper-table coverage for referenced `__NR_*` names. Runtime signals include correct handling of basic file/process syscalls, `mmap`, signal setup, `statx`, `rseq`, and expected recognition of newer numbers such as `futex_waitv`.
