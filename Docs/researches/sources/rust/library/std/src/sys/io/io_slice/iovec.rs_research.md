# Research: sources/rust/library/std/src/sys/io/io_slice/iovec.rs

## Purpose
This file implements `IoSlice` and `IoSliceMut` on platforms whose vectored I/O ABI uses an `iovec` layout.

## Important APIs/Data Structures
It defines transparent `IoSlice<'a>` and `IoSliceMut<'a>` wrappers around platform `iovec`, with `new`, `advance`, `as_slice`, `into_slice`, and `as_mut_slice` methods.

## Control Flow
Constructors store a base pointer and length from the input slice and preserve the Rust lifetime with `PhantomData`. `advance` checks bounds, moves the base pointer forward, and decreases the length. Accessors reconstruct Rust slices from the raw base pointer and stored length.

## Dependencies
It conditionally imports `hermit_abi::iovec`, `libc::iovec`, or SOLID socket `iovec`. It also uses `c_void`, `PhantomData`, and `slice`.

## Integration Points
Selected by `sys/io/mod.rs` for Unix-family, Hermit, SOLID, Trusty, and WASI targets. It underpins vectored read/write APIs in filesystem, networking, and process pipe implementations.

## Risks
The raw pointer reconstruction must match the exact platform `iovec` ABI and preserve lifetimes by convention. `advance` panics on over-advance; callers must not rely on silent truncation. Pointer casts differ slightly between mutable and immutable buffers.

## Test/Build Signals
Cross-target std builds validate layout compatibility. Vectored I/O tests for files, sockets, pipes, and `IoSlice::advance` behavior are the functional signal.
