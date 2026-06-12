# Research: sources/rust/library/std/src/os/hurd/raw.rs

## Purpose

`sources/rust/library/std/src/os/hurd/raw.rs` supplies hurd-specific raw C type aliases and, where present, the deprecated `stat` layout used by platform extension traits.

## Important APIs and Data Structures

- Raw/type aliases: `blkcnt_t` = `u64`, `blksize_t` = `c_long`, `dev_t` = `c_ulong`, `ino_t` = `u64`, `mode_t` = `c_uint`, `nlink_t` = `c_ulong`, `off_t` = `u64`, `time_t` = `c_long`, `pthread_t` = `c_long`.
- Stable API attributes include `stable(feature = "raw_ext", since = "1.1.0")`, `stable(feature = "pthread_t", since = "1.8.0")`.

## Control Flow

- There is little runtime control flow; this file is a compile-time ABI declaration layer.
- Architecture-specific `mod arch` blocks choose type aliases and `stat` field order for each supported target configuration.

## Dependencies

- Direct imports/re-exports include `use crate::os::raw::{c_long, c_uint, c_ulong}`.

## Integration Points

- Consumed by platform `fs::MetadataExt::as_raw_stat`, FFI users importing `std::os::<platform>::raw`, and compatibility code that mirrors C ABI names.
- Feeds the broader `std::os` raw-type story alongside the cross-platform `std::os::raw` compatibility module.

## Risks

- Any mismatch with libc headers breaks FFI, metadata accessors, or binary layout assumptions.
- Deprecated raw structs remain compatibility surface, so changes can be observable even when higher-level APIs are preferred.
- Architecture cfg drift is high risk because unsupported or newly added targets may select the wrong layout.

## Test and Build Signals

- Build signals are target `std` compilation and layout/type checks against libc for every gated architecture.
- Downstream signals include `MetadataExt::as_raw_stat` compatibility and C ABI interop tests using these aliases.
