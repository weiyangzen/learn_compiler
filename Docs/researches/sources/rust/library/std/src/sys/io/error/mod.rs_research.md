# Research: sources/rust/library/std/src/sys/io/error/mod.rs

## Purpose
Dispatches `std::sys::io::error` to the target-specific implementation selected by cfg.

## Important APIs/Data Structures
Uses `cfg_select!` to include and re-export one of `hermit`, `motor`, `sgx`, `solid`, `teeos`, `uefi`, `unix`, `wasi`, `windows`, `xous`, or `generic`.

## Control Flow
At compile time exactly one matching branch defines the public errno/error mapping functions consumed by `sys::io::mod.rs`.

## Dependencies
Depends on all sibling error modules but only compiles the active target branch.

## Integration Points
This is the central integration point between platform PAL error reporting and the target-independent `std::io::Error` interface.

## Risks
Risks include cfg overlap or gaps for new targets, accidental omission of `set_errno`/`errno_location` exports expected by `sys::io::mod.rs`, and inconsistent error-kind coverage across platforms.

## Test/Build Signals
Signals are cross-target std builds. Adding a target should fail clearly here if no branch matches.
