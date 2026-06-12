# Research: sources/rust/library/std/src/os/windows/thread.rs

## Purpose
This file adds Windows raw handle access to `std::thread::JoinHandle`.

## Important APIs/Data Structures
It implements `AsRawHandle` and `IntoRawHandle` for `thread::JoinHandle<T>`.

## Control Flow
`as_raw_handle` borrows the inner thread handle and returns its raw handle. `into_raw_handle` consumes the join handle, extracts the inner handle, and transfers the raw value to the caller.

## Dependencies
It depends on Windows raw handle traits, `crate::sys::{AsInner, IntoInner}`, and `crate::thread`.

## Integration Points
The module allows Windows FFI code to use native thread handles obtained from Rust join handles.

## Risks
`IntoRawHandle` transfers ownership; callers must eventually close or otherwise manage the handle correctly. Raw handles can outlive Rust's join bookkeeping if misused.

## Test/Build Signals
Windows thread extension tests should verify raw handle availability and ownership transfer. Compile tests protect trait impl availability through the Windows prelude/io modules.
