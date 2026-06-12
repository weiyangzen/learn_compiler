# Research: sources/rust/library/std/src/os/cygwin/fs.rs

## Purpose

This file defines Cygwin-specific extensions for `std::fs::Metadata`. It exposes a stable `MetadataExt` trait with direct accessors for Cygwin `stat` fields, including file birth time.

## Important APIs and Data Structures

- `pub trait MetadataExt` includes accessors for `st_dev`, `st_ino`, `st_mode`, `st_nlink`, `st_uid`, `st_gid`, `st_rdev`, `st_size`, access/modification/change times and nanoseconds, `st_blksize`, `st_blocks`, `st_birthtime`, and `st_birthtime_nsec`.
- `impl MetadataExt for Metadata` reads each value from `self.as_inner().as_inner()` and casts to stable Rust integer return types.
- Birth-time accessors are present here, unlike the AIX and Android traits in this work item.

## Control Flow

All methods are direct field accessors with casts. The file has no branching, allocation, or error-returning behavior.

## Dependencies

The file depends on `crate::fs::Metadata` and `crate::sys::AsInner`. Correctness depends on the Cygwin metadata backend exposing a `stat` structure with the named fields.

## Integration Points

Cygwin users import `std::os::cygwin::fs::MetadataExt` to access target-specific metadata beyond portable `std::fs::Metadata`. Internally, it bridges the public metadata wrapper to the Cygwin system representation.

## Risks

- Cygwin's POSIX compatibility layer may evolve field definitions or availability.
- Birth-time fields are target-specific; assuming them on other Unix modules would be incorrect.
- Casts are part of a stable API and may conceal platform type-width changes.
- Since the trait is public, signatures cannot be changed without breaking users.

## Test and Build Signals

Cygwin target compilation verifies field availability. Runtime tests should compare accessor values with Cygwin `stat` results for regular files and timestamps. Rustdoc/API tests should ensure the trait and all accessors remain visible under `std::os::cygwin::fs`.
