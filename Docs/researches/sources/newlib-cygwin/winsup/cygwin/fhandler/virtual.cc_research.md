# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/virtual.cc

## Purpose

`virtual.cc` provides the base handler for Cygwin virtual filesystems such as proc-like synthetic files. It implements common directory allocation, buffered file reads, seeking with buffer refresh, duplication, close cleanup, read-only metadata behavior, and virtual filesystem statvfs defaults.

## Important APIs/Data Structures

- `fhandler_virtual` extends `fhandler_base` and owns `filebuf`, `filesize`, `position`, and directory-open state expected by derived virtual handlers.
- `opendir()` allocates and initializes a `DIR` object and either attaches the existing fd or opens the handler on a newly allocated fd.
- `fill_filebuf()` is a virtual hook that derived handlers override to populate `filebuf` and `filesize`.
- `exists()` returns `virt_none` by default and is expected to be overridden by concrete virtual filesystems.

## Control Flow

Construction initializes an empty buffer, and destruction or close frees it unless the process has execed. `opendir()` validates path length, allocates `DIR`, dirname, and dirent storage, initializes Cygwin dir cookies/state, binds the fd to this handler, and marks close-on-exec. Directory position methods manipulate `DIR::__d_position` and dot/dotdot flags.

`lseek()` refreshes the file buffer first, then updates `position` according to `SEEK_SET`, `SEEK_CUR`, or `SEEK_END`, matching Linux proc behavior where seeking can refresh synthetic content. `read()` rejects directory reads with `EISDIR`, returns EOF if no file buffer exists, clamps requested length to available bytes, copies from `filebuf`, and advances `position`. `dup()` duplicates base state and copies the current file buffer into heap storage for the child handler. Writes fail with `EACCES`, and `open()` forces binary read/write flags.

## Dependencies

The file depends on Cygwin heap allocation, fd table helpers, dirent layout, path/device state from `fhandler_base`, ACL helpers, `statvfs`, and child exec state.

## Integration Points

Derived virtual filesystem handlers use this class for common open/read/lseek/dir lifecycle behavior. It also integrates with fd duplication, close-on-exec, ACL reads, `chmod`/`chown` denial, and `statvfs` reporting for read-only synthetic filesystems.

## Risks

Derived classes must keep `filebuf` and `filesize` consistent before base `read()` and `dup()` are used; duplicating with a null buffer or stale size would be unsafe. `opendir()` assigns `this` into the fd table for newly allocated descriptors, so ownership and close behavior must match fd lifecycle expectations. `lseek()` allows positions beyond the current size and later clamps reads, which is Linux-like but can hide negative or out-of-range positioning mistakes. ACL permissions are synthetic and only adjust read/execute bits after base ACL generation.

## Test/Build Signals

Build signals include dirent, ACL, statvfs, cygheap, and child-info dependencies. Runtime coverage should include opening virtual files and directories, reading empty and populated buffers, seeking set/current/end with buffer refresh, reading directories returning `EISDIR`, duplication preserving buffer content, close/free behavior across exec and non-exec paths, writes failing with `EACCES`, chmod/chown failing with `EPERM`, ACL GETACL permissions for files and directories, and `fstatvfs` returning read-only virtual filesystem defaults.
