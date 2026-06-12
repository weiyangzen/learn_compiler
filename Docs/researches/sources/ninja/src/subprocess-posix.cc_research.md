# Research: sources/ninja/src/subprocess-posix.cc

## Purpose
This file implements Ninja's POSIX subprocess backend. It starts shell commands with `posix_spawn`, captures combined stdout/stderr through pipes for normal build edges, supports console-attached subprocesses, detects child completion with `ppoll` or `pselect`, and translates process status into Ninja `ExitStatus` values.

## Important APIs/data structures
Key methods are `Subprocess::Start`, `OnPipeReady`, `TryFinish`, `Finish`, `Done`, `SubprocessSet::Add`, `DoWork`, `NextFinished`, and `Clear`. `Subprocess` stores `fd_`, `pid_`, cached `exit_status_`, output buffer `buf_`, and `use_console_`. `SubprocessSet` owns `running_`, `finished_`, signal handlers, saved signal mask/actions, and an optional GNU make jobserver fd.

## Control flow
`Start` creates an output pipe unless `use_console_` is set, configures spawn file actions, resets the child signal mask to the caller's previous mask, redirects stdin to `/dev/null`, redirects stdout/stderr to the pipe, and launches `/bin/sh -c <command>`. `DoWork` builds a poll/select set from active process fds plus the jobserver fd, temporarily unblocks signals, reacts first to interrupt signals, drains ready pipes via `OnPipeReady`, and moves completed subprocesses to `finished_`. Console processes have no pipe and are reaped opportunistically after `SIGCHLD` through `CheckConsoleProcessTerminated`. `Finish` performs final blocking `waitpid` if needed.

## Dependencies
The implementation uses POSIX APIs from `unistd.h`, `fcntl.h`, `sys/wait.h`, `spawn.h`, `signal.h`, `poll.h` or `select.h`, plus Ninja utilities `Fatal` and `SetCloseOnExec`. It depends on `exit_status.h` for `ExitSuccess`, `ExitInterrupted`, and failure statuses.

## Integration points
The build engine interacts with this through `subprocess.h`. Jobserver integration depends on `SetJobserverFD`. Console pool behavior depends on the `use_console` parameter passed by higher-level scheduling code. Signal behavior is process-global while a `SubprocessSet` exists, so construction/destruction integrate with Ninja's lifetime around build execution.

## Risks
Signal handling is subtle: `interrupted_` and `s_sigchld_received` are shared static flags, and missed or pending signals can affect cancellation responsiveness. `Clear` sends `interrupted_` to process groups for non-console children; if no interrupt signal is stored, callers must avoid relying on it as a generic cleanup kill. `posix_spawn` failures call `Fatal`, making many setup errors process-ending. `pselect` mode cannot handle fds at or above `FD_SETSIZE`.

## Test/build signals
`subprocess_test.cc` covers bad commands, signal interruption, console mode, multiple subprocesses, large `ppoll` process sets, stdin closure, and jobserver fd readiness. Successful POSIX builds require `posix_spawn` support and either `USE_PPOLL` or usable `pselect`.
