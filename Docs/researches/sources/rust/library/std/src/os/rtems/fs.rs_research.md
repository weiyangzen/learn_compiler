# Research: sources/rust/library/std/src/os/rtems/fs.rs

## Purpose
Provides RTEMS-specific `std::fs::Metadata` extension accessors. It exposes stable `MetadataExt` methods that mirror `stat` fields for device, inode, mode, ownership, size, timestamps, block size, and block count.

## Important APIs/Data Structures
The key API is the `MetadataExt` trait implemented for `crate::fs::Metadata`. Each method returns a primitive projection of the platform metadata. The implementation reaches through `Metadata::as_inner().as_inner()` to the underlying RTEMS `stat` representation.

## Control Flow
There is no branching control flow except fixed nanosecond timestamp behavior. Every accessor casts one raw field into the public return type. `st_atime_nsec`, `st_mtime_nsec`, and `st_ctime_nsec` always return `0`, indicating the visible RTEMS metadata layer here has only second-resolution fields.

## Dependencies
Depends on `crate::fs::Metadata` and `crate::sys::AsInner`. It relies on the internal metadata layout exposing fields with names compatible with POSIX `stat`.

## Integration Points
This file backs `std::os::rtems::fs::MetadataExt`, and is exported through `os/rtems/mod.rs`. Users reach it by importing the RTEMS platform extension trait.

## Risks
The implementation assumes raw metadata field widths fit the returned Rust integer types. The forced zero nanoseconds may surprise code that expects real subsecond timestamp precision from cross-Unix metadata APIs.

## Test/Build Signals
The file is gated by the RTEMS module build and uses `#[stable]` attributes. No local tests are present; correctness is signaled by successful RTEMS std builds and metadata extension compatibility tests elsewhere.
