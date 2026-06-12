# Research: sources/rust/library/std/src/os/l4re/raw.rs

## Purpose

`sources/rust/library/std/src/os/l4re/raw.rs` supplies l4re-specific raw C type aliases and, where present, the deprecated `stat` layout used by platform extension traits.

## Important APIs and Data Structures

- Public structs: `stat`.
- Raw/type aliases: `dev_t` = `u64`, `mode_t` = `u32`, `pthread_t` = `c_ulong`, `blkcnt_t` = `u64`, `blksize_t` = `u64`, `ino_t` = `u64`, `nlink_t` = `u64`, `off_t` = `u64`, `time_t` = `i64`, `blkcnt_t` = `i64`, `blksize_t` = `c_long`, `nlink_t` = `c_uint`, `off_t` = `i64`, `blksize_t` = `i32`, and 2 more.
- Stable API attributes include `stable(feature = "raw_ext", since = "1.1.0")`, `stable(feature = "pthread_t", since = "1.8.0")`.

## Control Flow

- There is little runtime control flow; this file is a compile-time ABI declaration layer.
- Architecture-specific `mod arch` blocks choose type aliases and `stat` field order for each supported target configuration.

## Dependencies

- Direct imports/re-exports include `use crate::os::raw::c_ulong`, `pub use self::arch::{blkcnt_t, blksize_t, ino_t, nlink_t, off_t, stat, time_t}`, `use crate::os::raw::{c_long, c_short, c_uint}`, `use crate::os::raw::{c_long, c_ulong}`, `use crate::os::raw::{c_int, c_long, c_uint}`, `pub use libc::{blkcnt_t, blksize_t, ino_t, nlink_t, off_t, stat, time_t}`, `use crate::os::raw::{c_int, c_long}`.
- The implementation depends on libc-compatible constants, layouts, or syscalls for the target.
- Conditional compilation gates include `cfg(target_arch = "mips")`, `cfg(target_env = "musl")`, `cfg(not(target_env = "musl"))`, `cfg(target_arch = "hexagon")`, `cfg(target_arch = "aarch64")`, `cfg(any(target_arch = "x86_64", target_arch = "powerpc64"))`.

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
