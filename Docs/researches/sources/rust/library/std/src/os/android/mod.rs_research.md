# Research: sources/rust/library/std/src/os/android/mod.rs

## Purpose

This file is the Android-specific `std::os::android` module root. It exposes Android filesystem, networking, and raw type extensions.

## Important APIs and Data Structures

- `pub mod fs` provides Android `MetadataExt`.
- `pub mod net` provides Android networking extension traits re-exported from Linux-style socket extensions.
- `pub mod raw` provides deprecated Android raw type aliases and architecture-specific `stat` layouts.
- The module is stable under `raw_ext`.

## Control Flow

There is no runtime control flow. The file only declares public submodules with module-level documentation and stability metadata.

## Dependencies

It depends on sibling files `fs.rs`, `net.rs`, and `raw.rs`, plus the broader standard library OS module configuration that selects this namespace for Android targets.

## Integration Points

This module is the public entry point for `std::os::android::*`. It integrates Android-specific filesystem metadata, Linux-derived networking extension traits, and legacy raw ABI aliases into the standard library.

## Risks

- Any submodule visibility change is a breaking API change.
- Android often shares Linux behavior but not every raw layout or platform capability is identical, so the root must expose only target-appropriate modules.
- Stability metadata must remain consistent with child APIs.

## Test and Build Signals

Successful Android target compilation and rustdoc namespace generation are the main signals. API tests should verify `std::os::android::{fs, net, raw}` remain visible and gated as expected.
