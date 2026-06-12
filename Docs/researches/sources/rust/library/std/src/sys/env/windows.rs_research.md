# Research: sources/rust/library/std/src/sys/env/windows.rs

## Purpose
Implements Windows environment enumeration, lookup, setting, and unsetting using UTF-16 Windows APIs.

## Important APIs/Data Structures
Defines `Env { base, iter }`, cloneable `EnvIterator`, `env`, `getenv`, unsafe `setenv`, unsafe `unsetenv`, plus `Debug`, `Iterator`, and `Drop` implementations.

## Control Flow
`env` calls `GetEnvironmentStringsW` and stores the base pointer for later `FreeEnvironmentStringsW`. `EnvIterator` walks null-terminated UTF-16 strings until double-null termination, splits at the first `=` after index 0, and yields owned pairs. `getenv` calls `GetEnvironmentVariableW`; mutation uses `SetEnvironmentVariableW` with null value for removal.

## Dependencies
Depends on Windows UTF-16 conversion traits, `c` bindings, `fill_utf16_buf`, `to_u16s`, `cvt`, and raw slice handling.

## Integration Points
Selected by `env/mod.rs` for Windows. Higher-level `std::env` relies on this for Unicode-preserving environment access.

## Risks
The iterator uses raw pointer traversal and must free the original block exactly once. Variables may start with `=`, so split logic must skip index 0. Interior NULs are rejected by conversion helpers.

## Test/Build Signals
Tests should cover variables beginning with `=`, invalid keys, block freeing, get/set/unset round trips, and empty environment blocks.
