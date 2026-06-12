# Research: sources/rust/src/build_helper/src/fs/tests.rs

## Purpose

This file exercises `recursive_remove` behavior across missing paths, files, directories, symlinks, readonly files, and error propagation.

## Important APIs and Data Structures

The tests live under `recursive_remove_tests` and import `recursive_remove`. They use standard filesystem APIs and temporary directories to construct removal scenarios.

## Control Flow

Each test creates a target shape, calls `recursive_remove`, and asserts the target is gone or that the expected error is returned. Symlink tests verify the symlink itself is removed without deleting the target content.

## Dependencies

It depends on temp filesystem state, `std::{env, fs, io}`, platform symlink support, and the build-helper filesystem module.

## Integration Points

These tests are the guardrail for bootstrap cleanup behavior, especially where removal needs to be safe across platforms and tolerant of already-missing paths.

## Risks

Filesystem tests can be platform-sensitive: symlink permissions, readonly semantics, and transient locks differ across Windows, macOS, Linux, and CI runners. The tests do not prove race-safety.

## Test and Build Signals

Signals are passing `cargo test -p build_helper fs`, correct cleanup assertions, and no platform-specific symlink/permission failures.
