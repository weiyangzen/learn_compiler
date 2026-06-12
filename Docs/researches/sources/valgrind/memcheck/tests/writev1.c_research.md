# Research: sources/valgrind/memcheck/tests/writev1.c

## Purpose

`writev1.c` tests syscall error handling for `writev()` and `readv()` with invalid buffers, invalid vector counts, and bogus iovec pointers. It checks that expected `errno` values are reported and that invalid writes do not corrupt the test file.

## Important APIs/Data Structures

The file defines two 8 KiB buffers, `buf_list`, a global file descriptor, and `wr_iovec` whose first entry uses `(caddr_t)-1`. It uses `open()`, `write()`, `close()`, `lseek()`, `writev()`, `read()`, `readv()`, and `unlink()`.

## Control Flow

`main()` creates a data file, writes one chunk, reopens it read/write, then calls `writev()` with an invalid base expecting `EFAULT`. It verifies the file did not gain extra data, tests negative iovec counts expecting `EINVAL`, tests bogus iovec pointer address `1` expecting `EFAULT`, unlinks the file, and exits.

## Dependencies

It depends on POSIX file and scatter/gather I/O APIs, `errno`, and libc headers. Memcheck/syscall wrappers must validate user buffers and iovec arrays.

## Integration Points

This is a Memcheck syscall-wrapper regression, including a comment reference to bug 424012 for bogus iovec pointer handling.

## Risks

It writes a fixed file name `writev_data_file` in the working directory. Negative iovec count conversion may vary by platform ABI. The use of `(caddr_t)` assumes the type is available from included headers.

## Test/Build Signals

Expected stderr includes `Test file created.`, `Received EFAULT as expected`, and `Received EINVAL as expected` messages. No positive return from invalid `readv/writev` calls should occur.
