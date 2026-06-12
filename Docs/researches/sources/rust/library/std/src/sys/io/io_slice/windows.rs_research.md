# Research: sources/rust/library/std/src/sys/io/io_slice/windows.rs

## Purpose
This file implements `IoSlice` and `IoSliceMut` using Windows `WSABUF` for vectored socket and handle I/O.

## Important APIs/Data Structures
It defines transparent wrappers around `c::WSABUF` with lifetime `PhantomData`. Methods are `new`, `advance`, `as_slice`, `into_slice`, and `as_mut_slice`.

## Control Flow
Constructors assert the input length fits in `u32`, store it in `WSABUF.len`, and store the buffer pointer. `advance` checks bounds, subtracts from the `u32` length, and advances `buf`. Accessors reconstruct Rust slices from the `WSABUF`.

## Dependencies
It depends on Windows PAL `c::WSABUF`, `PhantomData`, and `slice`.

## Integration Points
Selected by `sys/io/mod.rs` for Windows. Windows file handles and sockets consume these wrappers for `read_vectored` and `write_vectored`.

## Risks
Large buffers over `u32::MAX` panic. Raw slice reconstruction depends on the lifetime marker matching the original slice ownership. The immutable wrapper stores a mutable raw pointer because `WSABUF` does, so callers must preserve immutability invariants.

## Test/Build Signals
Windows std vectored I/O tests and builds are the main signals. No file-local tests exist.
