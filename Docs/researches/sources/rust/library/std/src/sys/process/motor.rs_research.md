# Research: sources/rust/library/std/src/sys/process/motor.rs

## Purpose

This file implements Motor OS process spawning and status types for std using `moto_rt`.

## Important APIs/Data Structures

Important types are `Stdio`, `Command`, `ExitStatus`, `ExitStatusError`, `ExitCode`, `Process`, `CommandArgs`, and `ChildPipe`. Important functions are `Command::spawn`, `read_output`, and `getpid`.

## Control Flow

`Command::new` initializes program state and removes Motor's terminal marker env var. `spawn` chooses stdin/stdout/stderr descriptors, captures environment into string pairs, builds `moto_rt::process::SpawnArgs`, calls `moto_rt::process::spawn`, and wraps returned pipe fds. `Process` waits, kills, or tries to wait through `moto_rt` and releases its handle on drop.

## Dependencies

The file depends on `moto_rt`, Motor OS string extensions, fd traits, `FileDesc`, shared `CommandEnv`, `map_motor_error`, and std process pipe structures.

## Integration Points

`sys/process/mod.rs` selects this module on Motor. `sys/paths/motor.rs` and `sys/pipe/motor.rs` provide related filesystem and pipe pieces.

## Risks

`stderr` selection appears to read `self.stdout` instead of `self.stderr`, which is a behavioral risk for redirected stderr. Several conversions from `File`, `Stdout`, and `Stderr` panic as not implemented. `getpid` panics because Motor pids are u64.

## Test/Build Signals

Tests should cover spawn argument/env/cwd propagation, stdin/stdout/stderr routing, stderr-specific redirection, process wait/try_wait/kill, handle release on drop, and unsupported `read_output` behavior.
