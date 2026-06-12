# Research: sources/rust/library/std/src/os/solaris/raw.rs

## Purpose
Provides deprecated Solaris raw type aliases and a raw `stat` struct for legacy compatibility.

## Important APIs/Data Structures
Aliases include block, device, inode, mode, link, offset, time, flags, and `pthread_t` types. The `#[repr(C)] pub struct stat` contains Solaris stat fields including second and nanosecond timestamp components plus `__unused`.

## Control Flow
No runtime control flow exists. The file defines types and layout.

## Dependencies
Depends on `crate::os::raw::c_long` and Unix raw `gid_t`/`uid_t` aliases. It intentionally does not use all fields from `libc` directly, instead pinning a legacy std layout.

## Integration Points
Used by `std::os::solaris::fs::MetadataExt::as_raw_stat` for deprecated raw-stat access and exported by `std::os::solaris::raw`.

## Risks
The `stat` layout is ABI-sensitive. Any mismatch with actual Solaris `libc::stat` makes the unsafe cast in `fs.rs` unsound or observably wrong. The module is deprecated, so new code should prefer `libc`.

## Test/Build Signals
Compile-time field layout and rustdoc stability/deprecation attributes are the main signals. No file-local tests are present.
