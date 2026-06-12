# Research: sources/rustup/src/env_var.rs

## Purpose

This module centralizes environment-variable manipulation for spawned commands, especially PATH-like variables and recursion counters. It ensures rustup can prepend/append directories without duplicate entries and increment numeric environment values.

## Important APIs and Data Structures

`RUST_RECURSION_COUNT_MAX` defines a recursion limit constant used elsewhere. `insert_path(name, prepend, append, cmd, process)` rewrites a path-list variable on a `Command`. `inc(name, cmd, process)` increments a numeric environment variable for a child command.

## Control Flow

`insert_path` reads the existing value from the `Process`, splits it with platform path semantics, and pushes requested prepend paths in reverse order to preserve final ordering while avoiding duplicates already in the deque. If an append path is supplied and absent, it is pushed to the back. The resulting path list is joined with `env::join_paths`; only successful joins are applied to the command. `inc` reads and parses the old value, defaults to zero, and writes old plus one.

## Dependencies

It depends on `std::env::split_paths/join_paths`, `VecDeque`, `PathBuf`, `Command`, and rustup's `Process` abstraction.

## Integration Points

Proxy execution and child command setup use this module to put toolchain and cargo bin directories on PATH and track recursive rustup invocations.

## Risks

Duplicate detection is exact path equality only; it does not canonicalize, normalize case, or resolve symlinks. Invalid joined paths are silently ignored. `inc` treats non-numeric values as zero, which is forgiving but can hide malformed environment state.

## Test/Build Signals

Unit tests cover unique prepending and appending with a `TestProcess`. Windows test setup uses `RegistryGuard` around PATH-related state. The expected command environment is checked through `Command::get_envs`.
