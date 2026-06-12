# Research: sources/rust/library/std/src/sys/paths/mod.rs

## Purpose

This file dispatches high-level OS path environment operations to target-specific implementations. It covers current directory, changing directory, executable path, temporary directory, home directory, and PATH-like list splitting/joining.

## Important APIs/Data Structures

It re-exports `JoinPathsError`, `SplitPaths`, `chdir`, `current_exe`, `getcwd`, `home_dir`, `join_paths`, `split_paths`, and `temp_dir` from a selected `imp` module.

## Control Flow

Compile-time `cfg_select!` chooses an implementation or a composed module for partial platforms. Hermit, Motor, SGX, and WASI combine supported functions with unsupported fallbacks; UEFI, Unix, Windows, and generic unsupported use a single implementation module.

## Dependencies

The file depends on target cfg selection and sibling modules under `sys/paths`.

## Integration Points

This module is consumed by `std::env` for current directory, PATH processing, executable lookup, temp dir, and home dir APIs. It is distinct from `sys/path`, which handles syntax-level `Path` parsing.

## Risks

Incorrect cfg composition can expose unsupported functions as supported or hide available functions. Partial target modules must keep their exported type names compatible with generic `std::env` expectations.

## Test/Build Signals

Build signals are all target cfg combinations compiling. Tests should cover `env::current_dir`, `set_current_dir`, `current_exe`, `split_paths`, `join_paths`, `temp_dir`, and `home_dir` per target.
