# Research: sources/rust/library/std/src/sys/process/unix/unix/tests.rs

## Purpose
Tests Unix-specific wait-status formatting and verifies that a panic in a child `pre_exec` closure does not unwind into the parent.

## Important APIs and Data Structures
Uses public `Command`, Unix `CommandExt`, `ExitStatusExt`, panic `catch_unwind`, and libc signal constants. It exercises `ExitStatus` display rather than spawning internals directly.

## Control Flow
`exitstatus_display_tests` constructs raw wait statuses and checks formatted strings for signal, core dump, normal exit, stopped, continued, and unrecognized cases. Linux architecture cfgs account for signal-number differences. `test_command_fork_no_unwind` installs a panicking `pre_exec`, runs `echo`, catches parent-side unwinding, and expects the child status to indicate termination by an abort-like signal.

## Dependencies
Depends on Unix `ExitStatusExt::from_raw`, command spawning, and platform wait macros. Emscripten and Apple tv/watch skip the fork panic test.

## Integration Points
Protects behavior in `unix.rs` around `ExitStatus::fmt` and child-after-fork panic handling.

## Risks
Raw wait-status magic values differ on some Unix families, so tests restrict the stopped/continued cases. The fork panic test depends on abort signal selection.

## Test and Build Signals
Passing tests indicate display output remains stable and child `pre_exec` panic isolation is preserved.
