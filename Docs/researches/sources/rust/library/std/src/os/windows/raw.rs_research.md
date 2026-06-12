# Research: sources/rust/library/std/src/os/windows/raw.rs

## Purpose
This file defines primitive Windows raw ABI aliases.

## Important APIs/Data Structures
`HANDLE` is `*mut c_void`. `SOCKET` is `u32` on 32-bit targets and `u64` on 64-bit targets.

## Control Flow
There is no runtime behavior. Conditional compilation selects the socket integer width.

## Dependencies
It depends on `crate::os::raw::c_void` and target pointer width cfgs.

## Integration Points
These aliases feed `std::os::windows::io::raw`, handle/socket wrappers, process/thread extensions, and downstream FFI code.

## Risks
Raw aliases carry no ownership or validity information. Treating `SOCKET` as pointer-like can run into provenance and width issues, especially on 64-bit targets.

## Test/Build Signals
Windows IO tests validate socket wrapper layout over these aliases. Cross-architecture builds check the cfg-selected width.
