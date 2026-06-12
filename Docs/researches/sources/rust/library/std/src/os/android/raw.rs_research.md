# Research: sources/rust/library/std/src/os/android/raw.rs

## Purpose

This file defines deprecated Android-specific raw type aliases and architecture-specific `stat` layouts for `std::os::android::raw`. It preserves historical standard-library ABI names while directing users to the external `libc` crate.

## Important APIs and Data Structures

- `pthread_t` is defined as `c_long`.
- The module re-exports architecture-specific `blkcnt_t`, `blksize_t`, `dev_t`, `ino_t`, `mode_t`, `nlink_t`, `off_t`, `stat`, and `time_t`.
- Three `arch` modules define layouts for `arm`/`x86`, `aarch64`/`riscv64`, and `x86_64`.
- Each `stat` is `#[repr(C)]`, `Clone`, and contains platform-specific field ordering, padding, timestamp fields, size/block fields, IDs, mode, and inode data.

## Control Flow

There is no runtime control flow. Conditional compilation selects exactly one architecture module for the current Android target. The top-level public re-export exposes the selected module's raw aliases and `stat` type.

## Dependencies

The file depends on `crate::os::raw` C primitive aliases and `crate::os::unix::raw::{gid_t, uid_t}`. Its definitions must match Android libc ABI layouts for each architecture. The whole module is deprecated but stable for compatibility.

## Integration Points

The Android filesystem extension uses `raw::stat` for deprecated `MetadataExt::as_raw_stat`. FFI-oriented user code may still import these aliases from `std::os::android::raw`, although the documented path is to use the `libc` crate instead.

## Risks

- `stat` layout mismatches are high-risk because `fs.rs` can reinterpret a `libc::stat` pointer as `raw::stat`.
- Architecture conditionals must stay aligned with supported Android target triples.
- Deprecated public aliases cannot be freely removed without breaking old code.
- Padding and field type differences between 32-bit and 64-bit Android are easy to regress.

## Test and Build Signals

Targeted Android builds for `arm`, `x86`, `aarch64`, `riscv64`, and `x86_64` verify cfg coverage and type availability. Stronger validation would compare `size_of`, `align_of`, and field offsets against libc for each architecture. Rustdoc should show the deprecation notice and stable aliases.
