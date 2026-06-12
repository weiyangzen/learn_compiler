# Research: sources/rust/library/std/src/sys/process/windows.rs

## Purpose
Implements Windows process creation, command-line construction, environment block handling, stdio handle preparation, process waiting/killing, and Windows exit-code representation.

## Important APIs and Data Structures
Key types are `EnvKey`, `Command`, `Stdio`, `Process`, `ExitStatus`, `ExitStatusError`, `ExitCode`, and `CommandArgs`. Helpers include `resolve_exe`, `search_paths`, `program_exists`, `make_command_line`, `make_envp`, and `make_dirp`.

## Control Flow
`spawn_with_attributes` captures env changes, resolves the executable using child PATH, app directory, system directories, and parent PATH, detects batch files and routes them through `cmd.exe`, builds a UTF-16 command line, environment block, cwd pointer, and `STARTUPINFO`. Stdio handles are duplicated or created under a global lock to avoid inheritable-handle races, then `CreateProcessW` is called. `Process` waits with `WaitForSingleObject`, reads exit codes, and kills with `TerminateProcess` while tolerating already-terminated access denial.

## Dependencies
Depends on Windows handle traits, `CreateProcessW`, path and arg helpers, process thread attributes, `CompareStringOrdinal` for env key ordering, and `child_pipe` for pipe creation/output reading.

## Integration Points
Backs Windows `std::process` and Windows-specific command/process extension APIs. Re-exports `ChildPipe` and `read_output` from `child_pipe.rs`.

## Risks
Windows command-line quoting and batch-file invocation are security-sensitive. Environment key comparison must match OS case folding. Inheritable handles are globally visible during creation, requiring the lock. Verbatim cwd paths need careful prefix stripping.

## Test and Build Signals
`windows/tests.rs` covers raw args, command-line quoting, Unicode env key comparison, executable resolution, suspended process thread handles, and overlapped handle fallback.
