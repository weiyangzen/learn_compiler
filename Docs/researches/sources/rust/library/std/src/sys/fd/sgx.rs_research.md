# Research: sources/rust/library/std/src/sys/fd/sgx.rs

## Purpose
Implements Fortanix SGX file descriptor operations over enclave usercalls.

## Important APIs/Data Structures
Defines `FileDesc { fd: Fd }`, constructors/accessors `new`, `raw`, `into_raw`, read/write/flush methods, vectored support, inner conversion traits, and `Drop`.

## Control Flow
Read and write operations call `usercalls::read`, `read_buf`, and `write` with `IoSlice`/`IoSliceMut`. `flush` calls `usercalls::flush`. Dropping a `FileDesc` calls `usercalls::close`; `into_raw` and `into_inner` use `ManuallyDrop` to avoid closing.

## Dependencies
Depends on `fortanix_sgx_abi::Fd`, SGX usercalls, `IoSlice`, `IoSliceMut`, `BorrowedCursor`, `ManuallyDrop`, and inner conversion traits.

## Integration Points
Selected by `fd/mod.rs` for Fortanix SGX. It is the descriptor wrapper for enclave-host I/O usercalls.

## Risks
Drop always closes unless ownership is manually extracted. Vectored support depends on usercall semantics. There are no raw Unix fd traits because SGX uses its own `Fd` type.

## Test/Build Signals
Tests should cover close-on-drop, `into_raw` no-close behavior, vectored read/write, and flush error propagation through usercalls.
