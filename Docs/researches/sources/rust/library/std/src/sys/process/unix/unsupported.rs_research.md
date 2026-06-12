# Research: sources/rust/library/std/src/sys/process/unix/unsupported.rs

## Purpose
Provides a Unix-shaped process backend for targets that are cfg-unix-like but do not support subprocesses.

## Important APIs and Data Structures
Extends common `Command` with unsupported `spawn` and `exec`. Defines `Process`, re-exports emulated `ExitStatus`, and defines `ExitStatusError(NonZero<c_int>)`.

## Control Flow
All active process operations return unsupported errors: `spawn`, `exec`, `output`, `kill`, `send_signal`, `send_process_group_signal`, `wait`, and `try_wait`. `Process::id` returns zero because no real process handle exists.

## Dependencies
Uses `crate::sys::pal::unsupported` helpers for standard unsupported errors, shared Unix command types, and the local `wait_status` module for Unix-like status encoding.

## Integration Points
Selected by `unix/mod.rs` for ESP-IDF, Horizon, Vita, and Nuttx. It allows higher layers to compile while making process creation fail at runtime.

## Risks
The backend must preserve enough API shape for the standard process facade and extension traits without pretending subprocesses work. Exit-status emulation can be used independently of actual spawning.

## Test and Build Signals
The wait-status emulation has comparison tests on Linux. Build success on unsupported targets is the main signal for the rest of this file.
