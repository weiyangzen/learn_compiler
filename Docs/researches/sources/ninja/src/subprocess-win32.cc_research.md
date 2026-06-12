# Research: sources/ninja/src/subprocess-win32.cc

## Purpose
This file implements Ninja's Windows subprocess backend. It starts commands with `CreateProcessA`, captures output using overlapped named pipes and an I/O completion port, handles Ctrl-C/Ctrl-Break notifications, and reports finished subprocesses to `SubprocessSet`.

## Important APIs/data structures
`Subprocess` owns a process handle `child_`, named pipe handle `pipe_`, an `OVERLAPPED` state, a fixed read buffer, `is_reading_`, and `use_console_`. `SubprocessSet` owns the static IO completion port `ioport_`, `running_`, and `finished_`. Important methods are `SetupPipe`, `Start`, `OnPipeReady`, `Finish`, `Done`, `NotifyInterrupted`, `DoWork`, and `Clear`.

## Control flow
`SetupPipe` creates an inbound overlapped named pipe, associates it with the completion port, starts `ConnectNamedPipe`, then opens and duplicates the write end as an inheritable child handle. `Start` opens `NUL` for stdin, sets standard handles unless the subprocess is a console process, and calls `CreateProcessA` directly without `cmd /c`. Missing executables are converted into a normal failed subprocess with diagnostic output. `DoWork` blocks on `GetQueuedCompletionStatus`, treats a null completion key as interruption, calls `OnPipeReady` for pipe completions, and queues finished subprocesses when the pipe closes. `Finish` waits on the process handle and maps `CONTROL_C_EXIT` to `ExitInterrupted`.

## Dependencies
The implementation depends on Windows process, named pipe, overlapped IO, console control, and handle APIs from `windows.h`. It also uses `Fatal`, `Win32Fatal`, and `GetLastErrorString` from `util.h`.

## Integration points
The public integration is `subprocess.h`, matching the POSIX backend's API. Higher-level build scheduling uses `Add`, `DoWork`, and `NextFinished` without platform-specific awareness. Console pool semantics are expressed by `use_console`, while interruption enters through `SetConsoleCtrlHandler` and the IO completion queue.

## Risks
All subprocess output capture depends on correct overlapped-pipe sequencing; a missed completion can stall the build loop. `CreateProcessA` receives `command.c_str()` cast to mutable memory, matching Win32's mutable command-line API but relying on the string buffer remaining valid during the call. Missing executable handling is intentionally nonfatal, while most other Win32 errors terminate Ninja. `Clear` sends `CTRL_BREAK_EVENT` to non-console process groups and assumes child process ids are valid group ids because non-console children were created with `CREATE_NEW_PROCESS_GROUP`.

## Test/build signals
`subprocess_test.cc` covers common Windows paths through bad command handling, simple commands, multiple subprocesses, and the expected missing-program output. Building this file requires Windows headers and libraries, with `CONTROL_C_EXIT` and named-pipe APIs available.
