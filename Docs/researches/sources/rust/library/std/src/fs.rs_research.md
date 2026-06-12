# Research: sources/rust/library/std/src/fs.rs

## Purpose

This file implements the public `std::fs` facade for cross-platform filesystem operations. It defines the public wrapper types for files, directories, metadata, permissions, file types, directory iterators, open options, directory builders, timestamps, and file-lock errors, then delegates platform-specific work to `crate::sys::fs` as `fs_imp`.

The module-level documentation emphasizes TOCTOU risks and points users toward atomic APIs such as `File::create_new`, keeping handles open, and using symlink-safe recursive deletion where supported.

## Important APIs and Data Structures

- `pub struct File { inner: fs_imp::File }`: public open-file handle implementing `Read`, `Write`, `Seek`, and `IoHandle`. It exposes `open`, unstable `open_buffered`, `create`, unstable `create_buffered`, `create_new`, `options`, `sync_all`, `sync_data`, file locking methods, `set_len`, `metadata`, `try_clone`, `set_permissions`, `set_times`, and `set_modified`.
- `pub enum TryLockError`: stable file-lock acquisition error with `Error(io::Error)` and `WouldBlock`; implements `Error`, `Debug`, `Display`, and `From<TryLockError> for io::Error`.
- `pub struct Dir { inner: fs_imp::Dir }`: unstable directory handle for relative file opening through `Dir::open` and `Dir::open_file`.
- `pub struct OpenOptions(fs_imp::OpenOptions)`: builder for read/write/append/truncate/create/create_new flags and `open`.
- `pub struct Metadata(fs_imp::FileAttr)`: file metadata wrapper exposing `file_type`, `is_dir`, `is_file`, `is_symlink`, `len`, `permissions`, and timestamp accessors.
- `pub struct FileTimes(fs_imp::FileTimes)`: builder-like timestamp payload for `set_accessed` and `set_modified`.
- `pub struct Permissions(fs_imp::FilePermissions)`: portable readonly flag wrapper with `readonly` and `set_readonly`.
- `pub struct FileType(fs_imp::FileType)`: portable type classification with `is_dir`, `is_file`, and `is_symlink`.
- `pub struct ReadDir(fs_imp::ReadDir)` and `pub struct DirEntry(fs_imp::DirEntry)`: directory iteration and entry metadata/path/name APIs.
- Free functions include `read`, `read_to_string`, `write`, unstable `set_times`, unstable `set_times_nofollow`, `remove_file`, `metadata`, `symlink_metadata`, `rename`, `copy`, `hard_link`, deprecated `soft_link`, `read_link`, `canonicalize`, `create_dir`, `create_dir_all`, `remove_dir`, `remove_dir_all`, `read_dir`, `set_permissions`, unstable `set_permissions_nofollow`, and `exists`.

## Control Flow

Most public APIs are thin wrappers that convert `AsRef<Path>` to `&Path`, delegate to `fs_imp`, and wrap returned platform structs into public types. For example, `metadata` maps `fs_imp::metadata` to `Metadata`, `read_dir` maps `fs_imp::read_dir` to `ReadDir`, and `OpenOptions::_open` maps `fs_imp::File::open` to `File`.

Convenience file-content helpers add small local logic. `read` opens a file, reads metadata to estimate capacity, allocates a `Vec` with `try_with_capacity`, then calls `io::default_read_to_end`. `read_to_string` performs the same size hinting into a `String` and calls `io::default_read_to_string`. `write` calls `File::create(path)?.write_all(contents)`.

`File::open`, `File::create`, and `File::create_new` are builder presets over `OpenOptions`. Buffered constructors allocate the `BufReader`/`BufWriter` buffer before opening or creating the file so allocation failure does not affect the filesystem.

Trait implementations for `Read`, `Write`, and `Seek` are centered on `&File`. The owned `File` impls delegate to `&File`, allowing methods that conceptually mutate file cursor/content to work through shared references where the OS handle supports it. `buffer_capacity_required` uses current metadata length and stream position to reserve space for `read_to_end` and `read_to_string`.

`DirBuilder::create` either delegates directly to `inner.mkdir` or calls the local recursive creation algorithm. The recursive algorithm walks ancestors upward until it finds an existing directory or root/empty path, counts missing directories, collects only those missing ancestors, then creates them in reverse order. Concurrent creation races are accepted when an `AlreadyExists` error now points to a directory.

`ReadDir` implements `Iterator<Item = io::Result<DirEntry>>` by mapping each platform entry into a public `DirEntry`. `DirEntry` then delegates `path`, `metadata`, `file_type`, and `file_name` to the platform entry.

## Dependencies

- `crate::sys::fs as fs_imp` supplies all OS-specific file, directory, metadata, permissions, timestamp, symlink, and path operations.
- `crate::sys::{AsInner, AsInnerMut, FromInner, IntoInner}` connects public wrappers to platform extension traits and std internals.
- `crate::io` provides `Read`, `Write`, `Seek`, vectored I/O types, buffered wrappers, default read helpers, `IoHandle`, and `io::Result`.
- `crate::path::{Path, PathBuf}` is the path abstraction for all public operations.
- `crate::ffi::OsString` is returned by `DirEntry::file_name`.
- `crate::time::SystemTime` is used for metadata timestamps and `FileTimes`.
- `crate::{error, fmt}` and `crate::sealed::Sealed` support error traits, formatting, and sealed extension behavior.
- Internal tests are conditionally included for supported targets under `#[cfg(test)] mod tests;`.

## Integration Points

- This is the primary public API surface for `std::fs`; platform-specific extensions in `std::os::$platform::fs` build on the same wrapper types and `AsInner`/`AsInnerMut` accessors.
- `File` integrates with the I/O trait ecosystem via `Read`, `Write`, `Seek`, `IoHandle`, and platform raw-handle/raw-fd conversions mentioned in comments.
- `OpenOptions` is used directly by users and by `File`/`Dir` convenience constructors. Invalid option combinations are mostly validated by the platform layer.
- `Metadata`, `Permissions`, `FileType`, and `FileTimes` bridge portable APIs to richer platform extension traits.
- `Path` and `PathBuf` extension methods elsewhere call into these module functions or mirror their behavior, especially existence and metadata queries.
- The module's stability attributes and diagnostic items expose stable and unstable library contracts to rustdoc, compiler diagnostics, and feature-gate checks.

## Risks

- TOCTOU races are intrinsic to filesystem operations. The file documents safer patterns, but APIs such as `metadata` followed by action, `set_permissions` on symlinks, and `exists` can still be misused in security-sensitive code.
- `remove_dir_all` has platform-dependent protection against symlink races; Miri, QNX, Redox, and VxWorks are explicitly called out as lacking the default protection.
- `Permissions::set_readonly(false)` can make files world-writable on Unix by setting owner, group, and other write bits; this is a documented portability footgun.
- `copy` may truncate the destination if source and destination refer to the same file; its exact fast-copy strategy and metadata behavior vary by platform.
- File locks are platform-specific, may be advisory or mandatory, can deadlock or behave unexpectedly when a handle/clone already holds a lock, and have Windows append-only limitations.
- Directory and file iteration order is unspecified; callers needing reproducibility must sort.
- Many wrappers trust `fs_imp` for error-kind mapping; documentation explicitly says some mappings are not part of the compatibility contract.
- The recursive directory creation logic uses `Path::is_dir` after `AlreadyExists`, which is acceptable for the race-tolerant contract but still observes filesystem state that may change immediately afterward.

## Test/Build Signals

- Internal tests are conditionally compiled only for test builds excluding targets such as Emscripten, WASI, SGX, Xous, and Trusty.
- Build signals include stability checking for many stable APIs plus unstable gates: `dirfd`, `file_buffered`, `fs_set_times`, and `set_permissions_nofollow`.
- Functional test coverage should exercise wrapper delegation, `OpenOptions` flag combinations, file lock errors including `WouldBlock`, recursive directory creation races, symlink metadata versus followed metadata, permission changes, file timestamp setters, directory iteration, and platform-specific recursive deletion behavior.
- No standalone command was run for this report; signals are inferred from the listed source file.
