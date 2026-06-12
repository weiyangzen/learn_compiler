# Research: sources/ninja/src/subprocess_test.cc

## Purpose
This file tests Ninja's subprocess abstraction across platform-specific backends. It validates command failure output, signal interruption, console-pool behavior, multi-process scheduling, large `ppoll` sets, stdin closure, and jobserver token notification.

## Important APIs/data structures
Tests use `SubprocessSet`, `Subprocess`, `ExitStatus`, and GoogleTest fixtures. `SubprocessTest` owns one `SubprocessSet`. POSIX-only code defines `ScopedPipe` to create and close pipe fds for jobserver simulation. `kSimpleCommand` varies by platform.

## Control flow
Each test adds one or more commands through `subprocs_.Add`, loops on `DoWork` until `Done` or interruption, then checks `Finish`, output, queue sizes, and work results. POSIX signal tests run shell commands that signal either themselves or the parent process. The jobserver test writes a byte to a mock pipe, configures `SetJobserverFD`, and expects `DoWork` to report `JobserverTokenAvailable`.

## Dependencies
The test depends on `subprocess.h`, `exit_status.h`, `test.h`, GoogleTest, and POSIX resource/pipe APIs when not on Windows. It also invokes host shell utilities such as `ls`, `id`, `pwd`, `sleep`, `cat`, `kill`, and Windows `cmd`.

## Integration points
These tests are a direct behavioral contract for both subprocess backends. They also exercise interaction with console pools and GNU make jobserver support, which are scheduler-facing features.

## Risks
The tests depend on host environment details: shell availability, terminal presence for the console test, fd limits for `SetWithLots`, and timing for `sleep`. The Windows "bad command" cases differ because missing programs are modeled as failed subprocesses instead of fatal process creation errors.

## Test/build signals
Passing this file indicates basic subprocess IO and lifecycle correctness. `SetWithLots` is compiled only with `USE_PPOLL` and may skip if `RLIMIT_NOFILE` is too low. The console test self-skips unless stdin/stdout/stderr are ttys.
