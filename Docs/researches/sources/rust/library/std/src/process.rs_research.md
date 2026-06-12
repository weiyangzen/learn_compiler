# Research: sources/rust/library/std/src/process.rs

## Purpose

`process.rs` is the public `std::process` facade for spawning child processes, configuring their standard streams and environment, waiting for completion, inspecting exit status, terminating the current process, and supporting arbitrary `main` return types through `Termination`.

## Important APIs and Data Structures

- `Command` wraps `sys::process::Command` and exposes builder methods for program, args, env mutations, current directory, stdio policy, spawning, status collection, and output capture.
- `Child` owns the process handle plus optional `ChildStdin`, `ChildStdout`, and `ChildStderr` pipes.
- `Stdio` describes `piped`, `inherit`, `null`, and conversions from child pipes, files, stdio handles, and anonymous pipe endpoints.
- `Output`, `ExitStatus`, `ExitStatusError`, and `ExitCode` represent captured child output, child termination, non-success child termination, and current-process exit codes.
- `exit`, `abort`, `id`, and `Termination` bridge process lifetime and runtime startup/shutdown behavior.

## Control Flow

`Command::new` constructs the platform command object, and builder calls mutate its inner command environment, cwd, arguments, and stdio settings. `spawn` delegates to `inner.spawn`, converting returned pipes into `Child`; `status` spawns then waits; `output` delegates to `imp::output`.

`Child::wait` drops stdin before waiting to avoid deadlock, while `try_wait` polls and `wait_with_output` drains stdout/stderr before returning an `Output`. Exit status helpers delegate to platform-specific status semantics. `Termination::report` converts `main` returns into `ExitCode`, printing `Debug` output for `Result::Err`.

## Dependencies

The file depends on `crate::sys::process` for all platform-specific process operations, `io` traits and buffers for child pipes, `fs::File` and anonymous pipes for stdio conversion, `OsStr`/`Path` for platform strings and paths, and `format_args_nl`/`fmt` for termination diagnostics.

## Integration Points

This module is exported as `std::process`, consumed by `rt::lang_start` through `Termination`, and extended by OS-specific process extension traits. It also integrates with `sys::exit` through `exit`, with `core::process::abort_immediate`, and with child pipe implementations from the platform layer.

## Risks

Process spawning semantics are platform-specific, especially PATH lookup, Windows batch-file escaping, and relative executable paths with `current_dir`. Pipe draining can deadlock if callers manually write stdin without concurrently reading output. `exit` bypasses Rust destructors and has C runtime concurrency caveats. `wait_with_output` currently unwraps read errors from child pipes, so platform read behavior matters.

## Test and Build Signals

Useful signals include `process/tests.rs`, doctests for public examples, cross-platform process tests for Unix and Windows, and builds across targets with different process backends. Regressions usually show as wrong exit codes/signals, invalid NUL handling, broken environment snapshots, debug-format changes, or deadlocks in piped stdin/stdout workflows.
