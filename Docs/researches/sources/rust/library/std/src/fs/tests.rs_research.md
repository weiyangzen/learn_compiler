# Research: sources/rust/library/std/src/fs/tests.rs

## Purpose

`tests.rs` is the main unit-test coverage for `std::fs` file, directory, metadata, link, copy, rename, lock, and timestamp behavior. It validates both platform-independent contracts and many Unix/Windows-specific filesystem extensions.

## Important APIs/Data Structures

- `File`, `OpenOptions`, `FileTimes`, `Dir`, and free functions from `crate::fs`.
- I/O traits from `crate::io::prelude::*`, plus `BorrowedBuf`, `SeekFrom`, and `ErrorKind`.
- Unix `FileExt`, `PermissionsExt`, and symlink helpers; Windows `OpenOptionsExt`, junctions, and symlink helpers.
- `TempDir`/`tmpdir()` isolate filesystem state for each test.
- `check!` unwraps results with expression context; `error_contains!` verifies display text.
- `got_symlink_permission()` probes Windows symlink privilege so symlink tests can skip when the host cannot create links.

## Control Flow

The file is organized as many independent `#[test]` functions. Most tests create a temporary directory, perform one filesystem operation sequence, assert observable file contents or metadata, and rely on `TempDir` cleanup. Early groups exercise basic create/open/read/write/remove, seek and EOF behavior, file locking, positional Unix I/O, `read_buf_at`, permission mutation, directory traversal, and recursive create/remove.

Later tests cover copy semantics, symlink and hard-link behavior, chmod/fchmod/sync/truncate, `OpenOptions` combinations, binary writes, `try_clone`, canonicalization, `DirEntry`, large directories, equality of metadata/file types, rename behavior, `FileTimes` and `fs::set_times`, symlink-following versus no-follow timestamp updates, and the `Dir` wrapper smoke tests. Platform-gated tests either use `#[cfg]` or return early on unsupported permissions/features.

## Dependencies

The tests depend on the filesystem backend, platform-specific `std::os::{unix,windows}::fs` extensions, thread scheduling for concurrent lock and directory creation tests, system clock/timestamp precision, and OS error mapping into `ErrorKind`. Windows AF_UNIX and hidden-file behavior tests also depend on lower-level `crate::sys` bindings and host OS support.

## Integration Points

This file validates the public surface exposed by `std::fs` and its OS extension traits. It is tightly coupled to `File`'s `Read`, `Write`, and `Seek` implementations, `Path`/metadata APIs, directory iterator behavior, symlink resolution, and `OpenOptions` validation. It also checks that new helpers such as `fs::set_times`, `fs::set_times_nofollow`, and `Dir::open_file` compose with existing metadata and I/O contracts.

## Risks

Filesystem tests are vulnerable to platform differences in locking support, symlink permissions, timestamp precision, unsupported timestamp-setting APIs, Windows sharing flags, and special files. Tests that rely on concurrency or TOCTOU behavior can be timing-sensitive. Several tests intentionally accept `Unsupported` or skip when host capabilities are absent, so regressions may be hidden on limited CI targets. The broad file also risks accidental behavior changes when platform-specific `cfg` blocks are edited.

## Test/Build Signals

Signals include successful `library/std` filesystem tests across Unix and Windows targets, correct `ErrorKind` values for invalid paths/options, stable file contents after copy/rename/link operations, correct lock blocking semantics, and metadata timestamps matching requested `FileTimes`. Platform CI should cover Unix `FileExt` positional I/O, Windows symlinks/junctions/hidden files, and unsupported-target fallbacks.
