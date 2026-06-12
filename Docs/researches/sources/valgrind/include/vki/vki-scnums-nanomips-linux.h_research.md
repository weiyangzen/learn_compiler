# Research: sources/valgrind/include/vki/vki-scnums-nanomips-linux.h

## Purpose

`vki-scnums-nanomips-linux.h` defines Linux syscall numbers for the nanoMIPS p32 ABI. Unlike MIPS o32, this table starts at zero and follows a compact asm-generic-like layout for Valgrind's nanoMIPS Linux syscall dispatch.

## Important APIs/Data Structures

- The exported interface is the `__NR_*` macro table for nanoMIPS p32 syscalls.
- Early entries cover asynchronous I/O, extended attributes, directory and descriptor operations, mount operations, and `statfs64`/`fstatfs64`.
- Later entries cover modern process, memory, module, scheduler, security, random, BPF, `execveat`, userfaultfd, `copy_file_range`, `preadv2`/`pwritev2`, protection keys, and `statx`.
- `__NR_Linux_syscalls` records the final p32 syscall offset as `291`.

## Control Flow

This is an include-guarded macro table with no conditional branches beyond the guard. Inclusion simply defines the nanoMIPS p32 syscall namespace for any code that needs to decode guest syscall numbers.

## Dependencies

The table is documented as derived from a MIPS Linux unistd header. It depends on the build system selecting it only for nanoMIPS Linux and on wrapper code using the p32 argument and structure ABI rather than MIPS o32 or MIPS64 assumptions.

## Integration Points

nanoMIPS Linux platform code uses these constants in syscall dispatcher tables and wrapper switches. The file integrates nanoMIPS with Valgrind's broader Linux syscall machinery by preserving the same `__NR_*` names used on other architectures while providing nanoMIPS-specific numbers.

## Risks

The table stops at `statx` and does not include newer shared syscall numbers present in several other architecture headers, so adding support requires careful comparison with the nanoMIPS kernel ABI. Confusing p32 with o32 or asm-generic numbering would misroute syscalls. The `__NR_Linux_syscalls` summary can become stale if newer syscalls are appended.

## Test/Build Signals

Build signals include successful nanoMIPS target compilation and no unresolved `__NR_*` references in nanoMIPS wrapper code. Runtime signals include correct execution of simple p32 binaries, recognition of descriptor/path syscalls such as `openat`, and expected handling or reporting for newer syscalls beyond the current table.
