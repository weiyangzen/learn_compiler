# Research: sources/rust/library/std/src/sys/process/windows/tests.rs

## Purpose
Tests Windows process internals: command-line construction, suspended process thread handles, environment key comparison, executable resolution, and overlapped pipe fallback.

## Important APIs and Data Structures
Uses `make_command_line`, `Arg`, `EnvKey` behavior through `Command::env`, Windows `CommandExt` and `ChildExt`, `resolve_exe`, `child_pipe`, and handle reads/writes.

## Control Flow
`test_raw_args` and `test_make_command_line` assert exact UTF-16 command-line strings for regular and raw args. `test_thread_handle` spawns `whoami` suspended, resumes the main thread, waits, and checks success. `windows_env_unicode_case` compares command env behavior with process env for tricky Unicode case pairs. `windows_exe_resolver` checks full paths, suffix handling, system search behavior, invalid names, and broken symlink discovery. `overlapped_handle_fallback` writes through a synchronous pipe while reading through an overlapped handle.

## Dependencies
Depends on Windows APIs, `cmd`, `whoami`, filesystem symlink support for part of the resolver test, and test helper temp dirs.

## Integration Points
Protects `windows.rs` and `child_pipe.rs` behavior used by public `std::process`.

## Risks
Some checks are environment-dependent, especially UWP restrictions and symlink permissions outside CI. Exact quoting assertions intentionally make command-line behavior hard to change accidentally.

## Test and Build Signals
Passing tests indicate Windows argument, environment, path resolution, process handle, and pipe behavior remain compatible with expected standard library semantics.
