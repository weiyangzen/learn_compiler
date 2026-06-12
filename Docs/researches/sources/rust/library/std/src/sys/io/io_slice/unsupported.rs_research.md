# Research: sources/rust/library/std/src/sys/io/io_slice/unsupported.rs

## Purpose
This fallback implements `IoSlice` and `IoSliceMut` without any platform vectored I/O ABI layout.

## Important APIs/Data Structures
`IoSlice<'a>` wraps `&'a [u8]`; `IoSliceMut<'a>` wraps `&'a mut [u8]`. Methods mirror the platform implementations: `new`, `advance`, `as_slice`, `into_slice`, and `as_mut_slice`.

## Control Flow
Immutable advance slices from `n..`. Mutable advance temporarily takes the current mutable slice, splits it at `n`, and keeps the remaining tail. Accessors return the wrapped slice.

## Dependencies
It depends only on `crate::mem` for `mem::take`.

## Integration Points
Selected by `sys/io/mod.rs` for targets without specialized `iovec`, Windows `WSABUF`, or UEFI layout. It preserves the public `IoSlice` surface even when true vectored syscalls are unavailable.

## Risks
Advance uses normal slice indexing/splitting, so over-advance panics. This layout is not suitable for passing directly to OS vectored I/O APIs.

## Test/Build Signals
Fallback target builds and generic `IoSlice` unit tests validate behavior. No local tests are present.
