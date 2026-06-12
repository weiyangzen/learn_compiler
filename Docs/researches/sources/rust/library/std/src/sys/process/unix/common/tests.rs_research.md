# Research: sources/rust/library/std/src/sys/process/unix/common/tests.rs

## Purpose
Validates shared Unix process behavior that must hold across the common command layer and both the `posix_spawn` and fork/exec paths.

## Important APIs and Data Structures
Tests use `Command`, `Stdio`, `ProgramKind`, `ExitStatusExt`, and libc signal APIs. The local `t!` macro unwraps syscall and process results with contextual panic messages.

## Control Flow
`test_process_mask` blocks `SIGINT`, spawns `cat`, sends the signal, writes through stdin, and verifies the child still echoes data, proving signal mask inheritance. Process group and `setsid` tests spawn hanging `cat` processes, then kill the negative process id. Each behavior is tested once on the likely `posix_spawn` path and once with `pre_exec` to force fork/exec. `test_program_kind` checks absolute, relative, and path lookup classification. `unix_exit_statuses` checks every 8-bit exit code against Unix wait-status encoding.

## Dependencies
Depends on libc signal masks, `kill`, and platform availability of `cat`. Several tests are ignored on macOS and emulated architectures where signal delivery or QEMU behavior is flaky.

## Integration Points
These tests guard behavior implemented in `common.rs` and consumed by `unix.rs`, especially signal inheritance and process group/session attributes.

## Risks
The tests rely on timing-sensitive signal delivery and external program availability. They intentionally skip Fuchsia for Unix exit-status assumptions.

## Test and Build Signals
Passing tests indicate both fast and fallback spawn paths preserve signal masks, process group controls, and exit-status conventions.
