# Research: sources/rust/library/std/src/os/android/fs.rs

## Purpose

This file defines Android-specific extensions for `std::fs::Metadata`. It exposes raw `stat` access for compatibility and stable accessor methods for common metadata fields.

## Important APIs and Data Structures

- `pub trait MetadataExt` includes deprecated `as_raw_stat(&self) -> &raw::stat` and accessor methods for device, inode, mode, link count, owner IDs, special-device ID, size, access/modification/change times and nanoseconds, block size, and block count.
- The implementation for `Metadata` reads from `self.as_inner().as_inner()`.
- `as_raw_stat` performs an unsafe pointer cast from `libc::stat` to `std::os::android::raw::stat`.
- The trait uses stable metadata feature attributes, while raw stat access is deprecated since 1.8.0.

## Control Flow

Accessor methods are direct field reads and casts. `as_raw_stat` is the only nontrivial operation: it reinterprets the backend metadata stat pointer as the deprecated Android raw `stat` type. No method performs allocation or returns `Result`.

## Dependencies

The file depends on `crate::fs::Metadata`, `crate::os::android::raw`, `crate::sys::AsInner`, and `libc::stat`. Correctness requires `raw::stat` to remain layout-compatible with the platform `libc::stat` for the supported Android architecture.

## Integration Points

Android users import `std::os::android::fs::MetadataExt` for platform metadata. The deprecated raw stat path integrates with `std::os::android::raw`, while the accessor methods integrate with the standard filesystem backend through `AsInner`.

## Risks

- The unsafe raw-stat cast is ABI-sensitive and deprecated because external `libc` definitions are preferred.
- Android `stat` layouts differ by architecture, so raw compatibility depends on the matching `raw.rs` definitions.
- Casts to stable return types must preserve expected values across Android API/architecture variations.
- Removing deprecated APIs would still be a public compatibility break without an edition or stability process.

## Test and Build Signals

Android target compilation and rustdoc are basic signals. Runtime tests should compare `MetadataExt` values with direct libc `stat` results on representative architectures. Deprecated raw access should remain compile-tested to catch layout or visibility regressions.
