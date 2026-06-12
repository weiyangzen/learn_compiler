# Research: sources/rust/library/std/src/sys/fs/unsupported.rs

## Purpose
This file provides a compile-time-complete filesystem backend for targets without filesystem support. It preserves the expected `std::sys::fs` API shape while making operations uninhabited or explicitly unsupported.

## Important APIs and Data Structures
- `File`, `FileAttr`, `ReadDir`, `DirEntry`, `FilePermissions`, and `FileType` are uninhabited wrappers around `!`.
- `OpenOptions`, `FileTimes`, and `DirBuilder` are constructible placeholders.
- Methods on uninhabited types return `self.0`, making them unreachable if no value can be constructed.
- Free functions such as `readdir`, `unlink`, `rename`, `rmdir`, `remove_dir_all`, `exists`, `readlink`, `symlink`, `link`, `stat`, `lstat`, `canonicalize`, and `copy` return `unsupported()`.

## Control Flow
`OpenOptions` setters accept all standard options but store no state. `File::open` and directory builder creation operations immediately return unsupported errors. Methods requiring an existing file, metadata, permission, type, read directory, or entry value are unreachable because those types cannot be constructed through this backend.

## Dependencies
The backend depends on common std types such as `OsString`, `Path`, `PathBuf`, `SystemTime`, I/O buffer types, `TryLockError`, and `crate::sys::unsupported`.

## Integration Points
`fs/mod.rs` selects this backend for targets that do not match any supported filesystem implementation. The module lets higher-level `std::fs` compile while consistently reporting lack of support at runtime.

## Risks
The main risk is accidental construction of uninhabited types through unsafe code or API mismatch with other backends. New filesystem methods added elsewhere must also be added here to keep unsupported targets compiling. Placeholder setters intentionally do nothing, so they must not be treated as evidence of actual feature support.

## Test and Build Signals
Build success for unsupported targets is the primary signal. Runtime tests should expect `Unsupported` errors from entry points rather than available filesystem behavior. Exhaustiveness around uninhabited types also provides compile-time evidence that unreachable methods cannot be called through safe construction.
