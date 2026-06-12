# Research: sources/rust/library/std/src/os/aix/fs.rs

## Purpose

This file defines AIX-specific extensions for `std::fs::Metadata`. It exposes a stable `MetadataExt` trait that provides direct access to fields from the target's underlying `stat` structure.

## Important APIs and Data Structures

- `pub trait MetadataExt` defines accessors for device, inode, mode, link count, owner IDs, special-device ID, size, access/modification/change times, nanosecond time components, preferred block size, and allocated block count.
- `impl MetadataExt for Metadata` reads values from `self.as_inner().as_inner()`.
- Time fields use AIX `timespec`-style members, accessing `st_atime.tv_sec`, `st_atime.tv_nsec`, and equivalent `mtime`/`ctime` fields.
- Numeric return types are normalized to Rust primitive integer types such as `u64`, `u32`, and `i64`.

## Control Flow

Every method is a direct field accessor. The trait defines the public contract, and the implementation casts platform `stat` fields into the trait's stable return types. There is no branching or error handling.

## Dependencies

The file depends on `crate::fs::Metadata` and `crate::sys::AsInner`. Its correctness depends on the AIX system metadata representation returned by the filesystem backend. Stability attributes mark both the module and trait methods as long-standing public API.

## Integration Points

Users import `std::os::aix::fs::MetadataExt` to access AIX metadata fields not present in portable `std::fs::Metadata`. Internally, the trait bridges the public `Metadata` wrapper to the platform `stat` data owned by `crate::sys`.

## Risks

- Field layout assumptions must match the AIX backend's `stat` representation.
- Casts can truncate if a platform type grows beyond the chosen Rust return type, though the return types are part of the stable API.
- Time handling differs from Linux-like `st_atime_nsec` field layouts because AIX uses nested `tv_sec`/`tv_nsec`.
- Any trait method addition or signature change affects public API compatibility.

## Test and Build Signals

The main signal is successful AIX target compilation and rustdoc generation. Runtime validation would compare `std::fs::metadata` accessors against known filesystem metadata on AIX. Cross-target builds should ensure this module is only compiled for AIX through the surrounding OS module configuration.
