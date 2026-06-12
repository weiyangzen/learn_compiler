# Research: sources/ninja/misc/jobserver_pool.py

## Purpose

`jobserver_pool.py` creates a GNU Make jobserver-compatible token pool, runs a command with appropriate `MAKEFLAGS`, and optionally verifies that all job slots were returned when the command exits.

## Important APIs and Data Structures

- `_IS_WINDOWS` selects Windows semaphore mode versus POSIX FIFO/pipe mode.
- Windows helpers are `create_sem()` and `check_sem_count()`.
- POSIX helpers are `create_pipe()`, `create_fifo()`, and `check_pipe_tokens()`.
- `main()` owns argument parsing for `--name`, `--pipe`, `--fifo`, `--no-check`, `--help-usage`, `--jobs`, and the command remainder.
- `MAKEFLAGS` encodes `-j<count>` and `--jobserver-auth` or `--jobserver-fds`.

## Control Flow

`main()` parses arguments and either runs the command directly when jobs are non-positive, creates a named semaphore on Windows, or creates a FIFO/pipe token pool on POSIX. It runs the command with the modified environment, checks token counts after successful completion unless disabled, closes handles/descriptors, removes FIFO files, and returns the command or validation exit code.

## Dependencies

It depends on Python 3, `subprocess`, platform APIs, POSIX `os.mkfifo`/file descriptors, and pywin32 modules on Windows.

## Integration Points

The script supports Ninja jobserver testing and multi-build scenarios where tools should honor GNU Make's jobserver protocol. CI runs related jobserver tests from Linux workflows.

## Risks

Windows mode requires pywin32, which is not part of the standard library. FIFO paths can collide if reused concurrently without a custom path. Token checking only runs after a zero command exit unless `--no-check` is set. Handle variables are initialized inside `try` blocks, so setup failures before assignment need careful exception behavior.

## Test and Build Signals

Signals include correct `MAKEFLAGS` format on each platform, direct command execution with `-j0`, detected missing/extra tokens, cleanup of FIFO files, and successful pywin32 semaphore lifecycle on Windows.
