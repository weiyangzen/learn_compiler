# Research: sources/rust/library/std/src/sys/process/unix/mod.rs

## Purpose
Selects and re-exports the Unix-family process backend for the current target. It is the module-level routing point between shared command state and platform-specific process implementations.

## Important APIs and Data Structures
Re-exports `Process`, `ExitStatus`, and `ExitStatusError` from the selected implementation. Re-exports shared `Command`, `CommandArgs`, `Stdio`, `ExitCode`, `ChildPipe`, `read_output`, `getpid`, and `getppid` from `common`.

## Control Flow
`cfg_select!` loads `fuchsia`, `vxworks`, `unsupported`, or default `unix` as `imp`. The unsupported branch also re-exports `output`, while default Unix uses `unix.rs`.

## Dependencies
Depends on `common.rs` for target-independent process command definitions. Target cfgs include Fuchsia, VxWorks, ESP-IDF, Horizon, Vita, and Nuttx.

## Integration Points
Used by the higher-level standard library process facade. It also defines Unix `EnvKey` as `OsString`, contrasting with Windows' case-insensitive key wrapper.

## Risks
Routing mistakes cause target-specific APIs to mismatch the public process facade. Unsupported targets still compile the common module for type sharing, so unused-code cfg handling matters.

## Test and Build Signals
The primary signal is successful cfg compilation on each target. Behavior tests live in the selected backend and common test modules.
