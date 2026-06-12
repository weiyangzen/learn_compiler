# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fcntl07B.c

## Purpose

`fcntl07B.c` is the named-pipe companion to `fcntl07.c`. It verifies that `fcntl(F_SETFD, FD_CLOEXEC)` closes a FIFO descriptor during `exec`, using an internal helper mode to inspect the descriptor after re-execution.

## Important APIs/Data Structures

- `TCID="fcntl07B"` and `TST_TOTAL=1`.
- Option table supports `-F` and internal `-T <fd>` helper mode.
- `npipe_fd` is the descriptor under test; `FIFONAME` is `"FiFo"`.
- `testfds[]` contains only `&npipe_fd`; `testfdtypes[]` names it `"named pipe"`.
- `do_exec()` forks and execs the helper; `test_open()` calls `fcntl(fd, F_GETFD, &status)` and exits `0` for `EBADF`.

## Control Flow

Normal mode resolves the executable path, installs fork-aware signal handling, creates a temp directory, creates a FIFO with `mkfifo`, and opens it `O_RDWR`. The loop sets `FD_CLOEXEC` on `npipe_fd`. Functional verification calls `do_exec()`, which execs the same program with `-T <fd>`. The helper returns `0` if the descriptor is closed after exec. The parent maps the helper status to pass, fail, or broken setup.

## Dependencies

The file depends on FIFO support from `<sys/stat.h>`/`mkfifo`, `open`, descriptor flags from `<fcntl.h>`, fork/exec/wait APIs, `search_path.h`, and the LTP harness.

## Integration Points

It is integrated as a single winsup API executable that also functions as its own child probe. The harness reports both syscall failure and post-exec descriptor leakage distinctly.

## Risks

The `-F` option updates `File1`, but setup always creates `FIFONAME`; the option is effectively stale for this variant. Opening a FIFO `O_RDWR` is platform-sensitive but avoids blocking on one-ended FIFO open. The helper uses `F_GETFD` with an extra argument and expects `EBADF` to indicate closure.

## Test/Build Signals

Build requires FIFO, fork, exec, wait, and `FD_CLOEXEC` support. Runtime pass means `F_SETFD` succeeded and the named-pipe descriptor was closed on exec. `TBROK` identifies mkfifo/open/fork/wait/exec infrastructure failures.
