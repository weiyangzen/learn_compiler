# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/dev_fd.cc

## Purpose

This file implements the fhandler for `/dev/fd` and `/dev/std{in,out,err}`-style virtual symlinks. It reports these paths as symbolic links and fills their link contents from the fhandler's native target name.

## Important APIs and Data Structures

- `fhandler_dev_fd` derives from `fhandler_virtual`.
- `exists()` returns `virt_symlink`, making matching paths behave as virtual symbolic links.
- `fstat()` reports symlink mode with standard read/execute bits plus write bits and uses `get_ino()` for the inode.
- `fill_filebuf()` obtains the link target through `get_native_name()`, frees any previous `filebuf`, and stores a duplicated target string.

## Control Flow

- Construction only initializes the virtual base class.
- `exists()` is unconditional: once path resolution selects this fhandler, the object is considered a symlink.
- `fstat()` delegates common metadata to `fhandler_base::fstat()` and then overrides mode and inode for symlink semantics.
- `fill_filebuf()` is called when virtual symlink content is needed. It fails if no native name is available; otherwise it replaces the stored buffer with the native path.

## Dependencies

- Cygwin virtual fhandler infrastructure from `fhandler_virtual`, including `filebuf` ownership and symlink read behavior.
- Base fhandler metadata helpers from `fhandler_base`.
- Path resolution code that maps `/dev/fd` and standard stream aliases to this class and provides `get_native_name()`.
- Memory helpers `free()` and `cstrdup()`.

## Integration Points

- Supports POSIX-style descriptor aliases by exposing Cygwin virtual entries as symlinks.
- Allows `readlink`, `stat`, and path resolution for standard descriptor paths to use the common virtual-symlink mechanism.
- Keeps symlink metadata consistent with other virtual fhandlers through `get_ino()` and `fhandler_base::fstat()`.

## Risks

- `exists()` does not validate a concrete descriptor by itself; correctness depends on path selection and `get_native_name()`.
- `fill_filebuf()` replaces `filebuf` manually, so ownership must remain aligned with `fhandler_virtual` expectations.
- If `get_native_name()` returns `NULL`, symlink content cannot be produced even though `exists()` reports a symlink.

## Test and Build Signals

- Build coverage should catch declaration drift for `fhandler_dev_fd`, `fhandler_virtual`, `get_native_name()`, and `filebuf`.
- Runtime tests should cover `lstat` and `readlink` on `/dev/fd`, `/dev/stdin`, `/dev/stdout`, and `/dev/stderr`, including descriptors with valid and invalid native targets.
- Integration tests should confirm these virtual links resolve consistently with Cygwin descriptor-table behavior.
