# Research: sources/ninja/src/subprocess.h

## Purpose
This header defines Ninja's cross-platform asynchronous subprocess abstraction. It exposes a passive `Subprocess` object and a `SubprocessSet` event loop that platform-specific implementations fill in for POSIX and Windows.

## Important APIs/data structures
`Subprocess` exposes `Finish`, `Done`, and `GetOutput`; construction, `Start`, and `OnPipeReady` are private and accessible to `SubprocessSet`. On Windows it stores process/pipe/overlapped handles. On POSIX it stores a pipe fd, pid, and cached exit status. `SubprocessSet` exposes `Add`, `DoWork`, `NextFinished`, `HasFinished`, and `Clear`; it stores `running_` and `finished_`.

## Control flow
Callers add commands with `SubprocessSet::Add`, repeatedly call `DoWork` while subprocesses are active, then consume completed jobs with `NextFinished`. `DoWork` returns `NoWork`, `JobserverTokenAvailable`, `SubprocFinished`, or `Interrupted`, allowing the scheduler to prioritize child completion and user cancellation over token acquisition.

## Dependencies
The header includes platform headers conditionally: Windows uses `windows.h`, POSIX uses `signal.h` and may gate `USE_PPOLL` for older FreeBSD. It depends on `exit_status.h` for return values and standard containers/string types.

## Integration points
This is the interface used by Ninja's build executor to run commands. The POSIX backend also exposes `SetJobserverFD` for jobserver integration. The `use_console` option ties into Ninja pools that let commands inherit the terminal instead of capturing output.

## Risks
The class owns raw process resources and raw `Subprocess*` pointers in queues/vectors; ownership discipline matters because callers often delete returned completed subprocesses. Platform fields differ substantially, so behavior parity depends on tests rather than shared implementation. Signal and console-control state is static in `SubprocessSet`, making multiple concurrent sets risky.

## Test/build signals
The main coverage is `subprocess_test.cc`. Platform build signals are compile-time selection of `subprocess-posix.cc` or `subprocess-win32.cc` and availability of `USE_PPOLL` for high-fd tests.
