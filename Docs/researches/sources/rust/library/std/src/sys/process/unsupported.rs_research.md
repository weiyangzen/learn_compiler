# Research: sources/rust/library/std/src/sys/process/unsupported.rs

## Purpose
Provides the non-Unix, non-Windows process backend for platforms without process support. It preserves the high-level process API surface while making actual process operations unsupported.

## Important APIs and Data Structures
Defines `Command`, `Stdio`, `ExitStatus`, `ExitStatusError(!)`, `ExitCode(u8)`, `Process(!)`, `CommandArgs`, `ChildPipe`, `read_output`, and `getpid`. `EnvKey` is `OsString`.

## Control Flow
`Command` records program, args, env, cwd, and stdio choices for introspection and debug output. `spawn` and `output` return unsupported errors. `Process` methods are unreachable because `Process` contains `!`. `ExitStatus` is a dummy successful status, while `ExitStatusError` is uninhabited.

## Dependencies
Uses generic command environment helpers, `File`, `StdioPipes`, unsupported syscall helper, and formatting.

## Integration Points
Used by targets outside the Unix/Windows process implementations. It lets shared public APIs such as `Command::get_args`, `get_envs`, and debug formatting compile.

## Risks
Debug and introspection behavior should stay consistent with real backends even though spawning fails. `ChildPipe::diverge` and uninhabited process status rely on impossible construction paths.

## Test and Build Signals
No dedicated local tests. Build coverage on unsupported targets is the primary validation; higher-level tests should expect unsupported errors rather than subprocess behavior.
