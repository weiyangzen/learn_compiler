# Research: sources/rust/library/std/src/process/tests.rs

## Purpose

`process/tests.rs` is the unit-test suite for `std::process` behavior. It validates command spawning, exit status reporting, standard I/O piping, current-directory handling, environment inheritance and overrides, NUL validation, debug formatting, Windows batch script behavior, and repeated termination operations.

## Important APIs and Data Structures

- Test helpers `known_command`, `shell_cmd`, `env_cmd`, and `run_output` provide portable commands and captured stdout handling.
- Tests exercise `Command`, `Child`, `Stdio`, `Output`, `ExitStatus`, child pipe `Read`/`Write`, and Unix `ExitStatusExt`.
- Platform cfgs and ignores cover Windows, Android, Apple non-macOS targets, VxWorks, Emscripten, and SGX.

## Control Flow

Most tests construct a `Command`, configure args/env/cwd/stdio, spawn or run it, then assert status and captured output. Pipe tests write to child stdin, explicitly drop it, read stdout, and wait. Environment tests compare child output from `env`/`set` after clearing, adding, removing, or mutating parent env at spawn time. Formatting tests build expected `Debug` strings, including Linux pidfd fields. Windows-only tests create temporary `.cmd` files and verify batch invocation.

## Dependencies

The suite depends on shell utilities (`/bin/sh`, `cmd`, `env`, `echo`, `mkdir`), `crate::test_helpers::tmpdir`, OS extension traits, `BorrowedBuf`, `MaybeUninit`, and platform-specific command availability.

## Integration Points

These tests are compiled through the `process.rs` test module gate and validate the public `std::process` facade against platform backends. They also cover integration with Unix extension traits and Windows batch-script special handling documented in `process.rs`.

## Risks

The tests are sensitive to target command availability, shell syntax, line endings, PATH behavior in constrained build environments, and platform-specific error kinds. Debug-format assertions are intentionally strict and may fail after legitimate formatting or backend field changes. Environment mutation tests must clean up parent env changes.

## Test and Build Signals

Passing signals include successful std unit tests for process on supported hosts, correct ignored tests on constrained targets, stable `ErrorKind::InvalidInput` for interior NULs, repeatable `wait` results, and no hangs in stdin/stdout pipe scenarios.
