# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fcntl07.c

## Purpose

`fcntl07.c` tests `fcntl(F_SETFD, FD_CLOEXEC)` on descriptors that should be closed across `exec`: a regular file and the write side of an anonymous pipe. It validates behavior by re-executing a helper mode of the same test binary.

## Important APIs/Data Structures

- `TCID="fcntl07"` and `TST_TOTAL=2`.
- Option table supports `-F <filename>` and internal `-T <fd>` helper mode.
- Globals include `file_fd`, `pipe_fds[2]`, `testfds[]`, `testfdtypes[]`, `subprog_path`, and `stat_loc`.
- `do_exec()` forks and `execlp`s the resolved helper path.
- `test_open()` checks `fcntl(fd, F_GETFD, &status)` and exits `0` only when the descriptor is closed with `EBADF`.

## Control Flow

Normal mode resolves the executable path via `search_path`, sets up a temp directory, opens a regular file, and creates a pipe. For each descriptor, the test calls `fcntl(fd, F_SETFD, FD_CLOEXEC)`. If the set succeeds and functional testing is enabled, it forks and execs itself with `-T <fd>`. The child helper checks whether that descriptor survived exec. The parent interprets exit status: `0` is pass, `2` is exec failure, `1` is abnormal wait, other codes are failed descriptor closure.

## Dependencies

The test depends on `fcntl`, `pipe`, `fork`, `execlp`, `waitpid`, `WIFEXITED`, `WEXITSTATUS`, `search_path.h`, and the LTP harness. It requires executable path resolution and a filesystem that can create writable files in the harness temp directory.

## Integration Points

It integrates with the test runner both as a normal test and as its own helper program. The `-T` mode is not a user-facing conformance scenario; it is the post-`exec` descriptor probe.

## Risks

The helper relies on fd numbers remaining meaningful across fork/exec until close-on-exec is applied. If `search_path` resolves the wrong executable, the result becomes a harness failure. Anonymous pipe creation is not checked for failure. The `fcntl(F_GETFD)` call passes an extra argument, tolerated by varargs but semantically unnecessary.

## Test/Build Signals

Build needs `FD_CLOEXEC`, `F_SETFD`, `F_GETFD`, pipe/fork/exec support, and `search_path.h`. Runtime `TPASS` confirms the descriptor was not open after exec; `TFAIL` or `TBROK` distinguishes close-on-exec failure from fork/wait/exec setup failures.
