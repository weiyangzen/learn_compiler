# Research: sources/valgrind/none/tests/linux/getdents_filter.c

## Purpose
This regression test checks that Valgrind-owned file descriptors are hidden from `/proc/self/fd` and `/proc/self/fdinfo`, including raw `getdents64` retry behavior when filtered entries consume a small buffer.

## Important APIs/data structures
The file defines a local `struct linux_dirent64` matching the kernel directory-entry layout. It uses `opendir()`, `readdir()`, `closedir()`, `open()`, `syscall(SYS_getdents64)`, `strtol()`, `mkdir()`, `fopen()`, `unlink()`, and `rmdir()`. `SMALL_BUF_SIZE` is 64 bytes to force multiple directory reads.

## Control flow
`test_retry_logic_with_small_buffer()` opens `/proc/self/fd`, repeatedly calls raw `getdents64`, parses each record by `d_reclen`, and prints numeric entries with a `retry:` prefix. `main()` runs that retry test, scans `/proc/self/fd`, scans `/proc/self/fdinfo`, then creates `testdir` with numeric filenames to confirm ordinary directories are not filtered.

## Dependencies
The test is Linux-specific: it depends on procfs, `SYS_getdents64`, and kernel-style `linux_dirent64` records. It also assumes the current directory is writable for temporary `testdir` creation.

## Integration points
The direct integration point is Valgrind's syscall wrapper for `getdents64` and the filtering logic that removes Valgrind internal descriptors from client-visible procfs directory listings. The regular-directory subtest protects against overbroad numeric-name filtering.

## Risks
Procfs may be unavailable in restricted environments, in which case parts of the test print unavailable and skip. Directory ordering is not controlled, so expected output must account for sorted or filtered normalization outside this source.

## Test/build signals
Build requires Linux syscall constants and directory APIs. Runtime success prints retry markers, client numeric descriptors, `fdinfo:` entries, and `regular:1000`/`regular:1001` without exposing Valgrind internal descriptors.
