# Research: sources/rust/library/std/src/os/windows/io/handle.rs

## Purpose
This file implements I/O-safety wrappers and traits for Windows `HANDLE` values.

## Important APIs/Data Structures
`BorrowedHandle<'a>` ties a raw handle to an owner lifetime. `OwnedHandle` closes with `CloseHandle` on drop. `HandleOrNull` and `HandleOrInvalid` model FFI return values with different sentinel errors. `NullHandleError`, `InvalidHandleError`, and `AsHandle` support validation and borrowing. Many `AsHandle`/`From<...> for OwnedHandle` impls connect files, stdio, child pipes, join handles, and anonymous pipes.

## Control Flow
Conversions from sentinel wrappers use `ManuallyDrop` to avoid closing handles after ownership transfer. Drop implementations close only valid sentinel values or owned handles. Cloning duplicates handles with `DuplicateHandle`, treating null stdio handles specially. Borrowing wraps raw values with lifetime-bound `BorrowedHandle`.

## Dependencies
It depends on raw handle traits, `crate::sys::c::{CloseHandle, DuplicateHandle, GetCurrentProcess}`, `fs`, `io`, `process`, `thread`, and shared inner-conversion traits.

## Integration Points
The module underpins Windows I/O safety in `std::os::windows::io` and supplies handle interop for filesystem, process, stdio, thread, and pipe APIs.

## Risks
Using the wrong sentinel wrapper can close or accept an invalid handle. `OwnedHandle` must not be used for registry keys or other resources requiring non-`CloseHandle` cleanup. Null stdio handles are valid in detached-console scenarios and must not be treated as ordinary errors.

## Test/Build Signals
Windows I/O safety tests should cover sentinel conversion failures, duplicate behavior, drop ownership, and `IsTerminal` delegation. Compile tests protect the broad trait impl surface.
