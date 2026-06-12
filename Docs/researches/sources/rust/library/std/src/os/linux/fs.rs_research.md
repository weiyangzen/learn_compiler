# Research: sources/rust/library/std/src/os/linux/fs.rs

## Purpose

`sources/rust/library/std/src/os/linux/fs.rs` defines linux-specific `std::fs` extension traits, primarily exposing raw `stat` metadata fields from `fs::Metadata` and any platform-only file-time controls.

## Important APIs and Data Structures

- Public traits: `MetadataExt`.
- Key methods/functions: `as_raw_stat(&self) -> &raw::stat`, `st_dev(&self) -> u64`, `st_ino(&self) -> u64`, `st_mode(&self) -> u32`, `st_nlink(&self) -> u64`, `st_uid(&self) -> u32`, `st_gid(&self) -> u32`, `st_rdev(&self) -> u64`, `st_size(&self) -> u64`, `st_atime(&self) -> i64`, `st_atime_nsec(&self) -> i64`, `st_mtime(&self) -> i64`, `st_mtime_nsec(&self) -> i64`, `st_ctime(&self) -> i64`, and 3 more.
- Stable API attributes include `stable(feature = "metadata_ext", since = "1.1.0")`, `stable(feature = "metadata_ext2", since = "1.8.0")`.

## Control Flow

- `MetadataExt` methods are implemented for `crate::fs::Metadata` and forward to the platform `stat` object through `self.as_inner().as_inner()`.
- Accessor methods cast native libc fields into the stable Rust return types advertised by the trait.
- The deprecated `as_raw_stat` path returns a reference to the platform raw `stat` layout for compatibility.

## Dependencies

- Direct imports/re-exports include `use crate::fs::Metadata`, `use crate::os::linux::raw`, `use crate::sys::AsInner`.
- The implementation depends on libc-compatible constants, layouts, or syscalls for the target.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.
- Conditional compilation gates include `cfg(target_env = "musl")`, `cfg(not(target_env = "musl"))`, `cfg(all(target_env = "gnu", target_pointer_width = "32"))`.

## Integration Points

- Integrates with `crate::fs::Metadata` returned by `metadata`, `symlink_metadata`, and file metadata calls.
- Connects platform `std::os::<platform>::fs` traits to the lower-level sys metadata representation and raw `stat` compatibility modules.

## Risks

- Raw metadata methods are ABI-sensitive; field width, signedness, and timestamp layout must match the target's libc contract.
- The compatibility `as_raw_stat` method exposes target-specific layout and should not be treated as cross-Unix portable.
- Build coverage must include the exact target cfgs because several fields only exist on specific OS variants.

## Test and Build Signals

- Useful signals are successful `std` builds for the target, rustdoc examples compiling under the documented cfg, and metadata smoke tests checking field values against `stat`.
- For time fields, tests should cover seconds/nanoseconds conversion and any birth/creation-time fields when the platform exposes them.
