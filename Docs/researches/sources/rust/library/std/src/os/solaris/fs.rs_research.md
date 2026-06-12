# Research: sources/rust/library/std/src/os/solaris/fs.rs

## Purpose
Implements Solaris-specific metadata extensions for `std::fs::Metadata`, including a deprecated raw `stat` view and accessor methods for individual fields.

## Important APIs/Data Structures
The public trait is `MetadataExt`. It exposes `as_raw_stat` plus `st_dev`, `st_ino`, `st_mode`, link/owner/device/size fields, second and nanosecond timestamps, block size, and block count. The raw view uses `crate::os::solaris::raw::stat`.

## Control Flow
Accessor methods directly project from `self.as_inner().as_inner()`. `as_raw_stat` performs an unsafe pointer cast from the internal `libc::stat` layout to the deprecated Solaris raw `stat` layout.

## Dependencies
Depends on `crate::fs::Metadata`, `crate::sys::AsInner`, and the deprecated `os::solaris::raw` module. It assumes the local `raw::stat` layout matches `libc::stat` closely enough for reference casting.

## Integration Points
Forms `std::os::solaris::fs::MetadataExt`, exported by `os/solaris/mod.rs`. The cross-Unix `std::os::unix::fs::MetadataExt` can build on similar platform-specific metadata accessors.

## Risks
The raw stat cast is layout-sensitive and unsafe. It is deprecated but still part of the compatibility surface. Timestamp nanoseconds are real fields here, unlike some targets that synthesize zeros.

## Test/Build Signals
No local tests appear. Build signals include Solaris target compilation, rustdoc deprecation/stability checks, and any metadata tests that compare raw stat field behavior.
