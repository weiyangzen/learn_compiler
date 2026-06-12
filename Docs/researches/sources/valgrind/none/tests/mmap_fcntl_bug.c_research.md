# Research: sources/valgrind/none/tests/mmap_fcntl_bug.c

## Purpose

`mmap_fcntl_bug.c` reproduces regressions where Valgrind's handling of `mmap` interfered with file locks or file offsets. It opens a writable file, takes a byte-range write lock, maps the file privately, verifies the file offset is unchanged, then forks a child that must fail to acquire the same lock.

## Important APIs/Data Structures

- `struct flock fl` describes a write lock on byte range `[0, 1)`.
- `file` is hardcoded to `mmap_fcntl_bug.c`; the commented `argv[1]` shows the original parameterized intent.
- `fd` is opened with `O_RDWR` and used for both `fcntl` locking and `mmap`.
- `initial` records the result of `lseek(fd, 123, SEEK_SET)`.
- Child exit status communicates whether the lock was incorrectly dropped.

## Control Flow

`main()` opens the hardcoded file, seeks to offset 123, verifies the current offset, initializes and applies the write lock, and calls `mmap(NULL, getpagesize(), PROT_READ|PROT_WRITE, MAP_PRIVATE, fd, 0)`.

After mapping, it verifies `lseek(fd, 0, SEEK_CUR)` still reports 123. It forks. The child attempts `F_SETLK` on the same range; success means the parent lock was lost and the child exits 1, while failure is expected and exits 0. The parent waits and reports pass/fail via `errx()` or a final stderr pass line.

## Dependencies

- Standard/POSIX headers: `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<fcntl.h>`, `<sys/mman.h>`, `<sys/types.h>`, `<sys/wait.h>`, and `<err.h>`.
- Requires a writable normal file named `mmap_fcntl_bug.c` in the current working directory.
- Requires POSIX advisory locking, `fork`, `wait`, `mmap`, and `lseek`.

## Integration Points

- Integrates with the none-test suite as a syscall behavior regression for bugs noted in comments, including lock preservation and fd-position preservation across mmap handling.
- Stresses Valgrind's file-descriptor bookkeeping when mapping a file without closing or reopening in a way visible to `fcntl` locks.
- Emits its final pass indication to stderr: `Child exited with zero (TEST PASSED).`

## Risks

- The hardcoded relative filename makes the test sensitive to current working directory.
- Advisory lock semantics can differ across filesystems or platforms.
- The mapped page is not unmapped explicitly, relying on process exit cleanup.
- If another process locks the same byte range, setup can fail before the intended regression check.

## Test/Build Signals

- Pass signal: stderr contains `Child exited with zero (TEST PASSED).` and exit status is zero.
- Failure signals include `zero offset from initial after mmap differs from 123 (TEST FAILED)` or `Child got lock, we must have dropped it (TEST FAILED)`.
- Build signal is successful POSIX C compilation with `<err.h>` available.
