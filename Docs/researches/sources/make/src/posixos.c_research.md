# Research: sources/make/src/posixos.c

## Purpose

`posixos.c` implements GNU Make's POSIX-style operating-system services. It checks standard descriptor availability, manages close-on-exec and append flags, creates bad stdin and anonymous temp descriptors, implements pipe/FIFO jobserver token coordination, and implements file-lock based output-sync mutexes.

## Important APIs/Data Structures

- `check_io_state()` computes `IO_STDIN_OK`, `IO_STDOUT_OK`, `IO_STDERR_OK`, and `IO_COMBINED_OUTERR`.
- Jobserver state under `MAKE_JOBSERVER`: `job_root`, `job_fds[2]`, `job_rfd`, `token`, `enum js_type { js_none, js_pipe, js_fifo }`, `js_type`, and `fifo_name`.
- Jobserver APIs implemented here include `jobserver_setup()`, `jobserver_parse_auth()`, `jobserver_get_auth()`, `jobserver_get_invalid_auth()`, `jobserver_enabled()`, `jobserver_clear()`, `jobserver_release()`, `jobserver_acquire_all()`, `jobserver_pre_child()`, `jobserver_post_child()`, `jobserver_signal()`, `jobserver_pre_acquire()`, and `jobserver_acquire()`.
- Output-sync state under enabled output sync: `osync_handle`, `osync_tmpfile`, `sync_root`, plus `MUTEX_PREFIX`.
- Output-sync APIs implemented here include `osync_enabled()`, `osync_setup()`, `osync_get_mutex()`, `osync_parse_mutex()`, `osync_clear()`, `osync_acquire()`, and `osync_release()`.
- Descriptor helpers include `get_bad_stdin()`, `fd_inherit()`, `fd_noinherit()`, `fd_set_append()`, `fd_reset_append()`, and `os_anontmp()`.

## Control Flow

`check_io_state()` lazily checks stdin/stdout/stderr with `fcntl()` and then compares stdout/stderr device/inode pairs to determine whether they are the same sink.

`jobserver_setup()` marks this process as root, prefers FIFO style when available and requested, otherwise creates a pipe, sets both descriptors close-on-exec by default, creates an interrupt helper descriptor when needed, writes `slots` one-byte tokens, and configures read-side blocking according to whether `pselect()` is used. `jobserver_parse_auth()` accepts either `fifo:<path>` or `rfd,wfd`, validates/open descriptors, creates the helper descriptor, and makes jobserver descriptors non-inheritable by default. `jobserver_get_auth()` serializes auth for children; `jobserver_get_invalid_auth()` returns `--jobserver-auth=-2,-2` for non-recursive pipe children.

Token release writes one byte to the write descriptor. `jobserver_acquire_all()` switches to blocking, closes the write side, drains all remaining tokens, logs, clears state, and returns the count. Recursive child setup temporarily clears `FD_CLOEXEC` for pipe jobserver descriptors, then restores it after spawn.

`jobserver_acquire()` has two implementations. With `pselect()`, it atomically waits for the token descriptor or `SIGCHLD`, optionally with a one-second timeout for load checks, then nonblocking-reads a token. Without `pselect()`, it uses a duplicated read descriptor that the signal handler can close, temporarily installs interruptible child/alarm handlers, performs `read()`, restores restartable handlers, and reports whether a token was obtained.

Output sync uses a temporary file as a lock target. `osync_setup()` creates the temp file and marks it close-on-exec. Children receive a `fnm:<path>` mutex string and open it with `osync_parse_mutex()`. `osync_acquire()`/`osync_release()` use `fcntl(F_SETLKW)` write locks on byte 0. Root cleanup unlinks the mutex temp file.

Descriptor utilities create broken-pipe stdin for parallel children, set/clear close-on-exec, force regular stdout/stderr into append mode, restore previous flags, and create anonymous temp files with `O_TMPFILE` or `tmpfile()`/`dup()` when possible.

## Dependencies

`posixos.c` includes `makeint.h`, POSIX headers such as `stdio.h`, `fcntl.h`, and optional `sys/select.h`, plus `debug.h`, `job.h`, and `os.h`. It depends on helper APIs from `misc.c` and `output.c` such as `get_tmpdir()`, `get_tmpfd()`, `xmalloc()`, `xstrdup()`, `perror_with_name()`, `pfatal_with_name()`, and diagnostics. It also depends on `job.c` for `child_handler`, `jobserver_tokens`, and signal-driven child reaping semantics.

## Integration Points

- `main.c` uses this implementation through `os.h` to establish jobserver auth, output-sync mutexes, and cleanup.
- `job.c` calls jobserver acquire/release/pre/post/signal APIs around child scheduling and execution.
- `output.c` calls `check_io_state()`, descriptor inheritance/append helpers, `os_anontmp()`, and `osync_*()` while capturing and dumping synchronized output.
- `misc.c` calls `os_anontmp()` from `get_tmpfd(NULL)` before falling back to named temp files.
- Recursive make environment construction uses `jobserver_get_invalid_auth()` to prevent non-recursive children from inheriting usable pipe auth.

## Risks

- Jobserver token accounting and descriptor inheritance are deadlock-sensitive; leaked or prematurely closed descriptors can stall parallel builds.
- FIFO setup constructs names from temp dir and PID; stale files or unsupported FIFO behavior are platform risks.
- The non-`pselect()` acquire path relies on signal handler behavior and a duplicated descriptor closed on `SIGCHLD`; changing it can reintroduce missed wakeups.
- `jobserver_clear()` avoids freeing `fifo_name` while handling fatal signals, so cleanup behavior differs in signal paths.
- Output-sync locking uses advisory `fcntl` locks; behavior depends on filesystem semantics.
- `os_anontmp()` degrades when `O_TMPFILE` fails and caches that failure; temp behavior can differ by filesystem and temp directory selection.

## Test/Build Signals

- Parallel recursive make tests with pipe and FIFO jobserver styles validate setup, auth strings, inheritance, token acquisition, release, and cleanup.
- Tests with child exits while waiting for tokens exercise `pselect()` and non-`pselect()` wakeup paths.
- Output-sync parallel tests validate mutex parsing, lock acquisition/release, root unlink cleanup, and behavior when lock files cannot be opened.
- Descriptor tests should cover stdout/stderr same-file detection, append-mode preservation, close-on-exec behavior, and bad stdin for parallel jobs.
- Build configurations should cover `MAKE_JOBSERVER`, `JOBSERVER_USE_FIFO`, `HAVE_PSELECT`, `NO_OUTPUT_SYNC`, `O_TMPFILE`, and missing `F_GETFD`/`F_SETFD`/`O_APPEND` support.
