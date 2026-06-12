# Research: sources/rust/library/std/src/sys/fd/mod.rs

## Purpose
Dispatches platform-specific file descriptor abstractions for internal std I/O code.

## Important APIs/Data Structures
Uses `cfg_select!` to expose `unix`, `hermit`, `motor`, `sgx`, or no module for unsupported targets.

## Control Flow
At compile time, the target cfg selects the module that defines `FileDesc` and associated raw/owned descriptor conversions used by higher-level file, pipe, and network code.

## Dependencies
Depends on local fd backend modules and target cfg predicates.

## Integration Points
This is the `std::sys::fd` entry point. Unix and WASI share the Unix backend; Hermit, Motor, and SGX have custom implementations.

## Risks
Targets not matched expose no fd abstraction from this module. Wrong cfg selection can break I/O trait integration or raw descriptor ownership.

## Test/Build Signals
Build failures in I/O modules are the main signal when a target lacks expected fd support.
