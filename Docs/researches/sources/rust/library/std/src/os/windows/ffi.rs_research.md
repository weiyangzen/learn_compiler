# Research: sources/rust/library/std/src/os/windows/ffi.rs

## Purpose
This file exposes Windows-specific `std::ffi` extensions for lossless conversion between Rust OS strings and potentially ill-formed UTF-16 used by Windows APIs.

## Important APIs/Data Structures
`OsStringExt::from_wide` builds an `OsString` from a `&[u16]`. `OsStrExt::encode_wide` returns `EncodeWide`, an iterator over `u16` code units. `EncodeWide` implements `Clone`, `Debug`, `Iterator`, and `FusedIterator`.

## Control Flow
`from_wide` constructs a WTF-8 buffer from UTF-16 code units and wraps it into the platform OS string buffer. `encode_wide` delegates to the inner WTF-8 encoder. Iteration simply forwards `next` and `size_hint`.

## Dependencies
It depends on `alloc::wtf8`, `crate::ffi::{OsStr, OsString}`, sealed traits, and `crate::sys::os_str::Buf`.

## Integration Points
The traits are re-exported through `std::os::windows::prelude`, forming the standard bridge between Windows `WCHAR` APIs and Rust `OsStr`/`OsString`.

## Risks
The API deliberately preserves ill-formed UTF-16; callers who assume valid Unicode may mishandle isolated surrogates. `encode_wide` does not add a terminating NUL, so FFI callers must add one when required.

## Test/Build Signals
Doc examples validate round-tripping. Broader OS string tests should cover isolated surrogate preservation, iterator behavior, and debug formatting.
