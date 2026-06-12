# Research: sources/newlib-cygwin/winsup/cygwin/dir.cc

## Purpose

`dir.cc` implements Cygwin's exported POSIX directory functions on top of the internal `fhandler_base` abstraction. It covers `opendir`, `fdopendir`, `readdir`, `readdir_r`, `posix_getdents`, directory positioning, close variants, `mkdir`, and `rmdir`. The file is mostly a syscall wrapper layer: it validates POSIX inputs, converts paths into fhandlers with `build_fh_name`, delegates filesystem-specific work to the selected fhandler, and translates unusual Cygwin or Windows behavior into POSIX-style results and `errno`.

## Important APIs/Data Structures

- `DIR` uses Cygwin-private fields such as `__d_cookie`, `__d_fd`, `__fh`, `__d_dirent`, `__d_position`, `__d_dirname`, and `__flags`.
- `dirfd`, `opendir`, `fdopendir`, `readdir`, `readdir_r`, `telldir`, `seekdir`, `rewinddir`, `closedir`, `fdclosedir`, `mkdir`, and `rmdir` are exported C interfaces.
- `readdir_worker` is the shared implementation for `readdir` and `readdir_r`.
- `posix_getdents` fills `struct posix_dent` buffers using a cached `DIR *` attached to the file descriptor fhandler.
- Directory flags include `dirent_saw_dot`, `dirent_saw_dot_dot`, `dirent_isroot`, and `dirent_info_mask`.
- `fhandler_base` virtual methods used here include `opendir`, `readdir`, `telldir`, `seekdir`, `rewinddir`, `closedir`, `mkdir`, and `rmdir`.

## Control Flow

Opening a directory starts by resolving the path with `build_fh_name(name, PC_SYM_FOLLOW)`. `opendir` rejects resolution errors, nonexistent paths, and non-directories, then calls `fh->opendir(-1)`. If the open fails, the temporary fhandler is deleted; if it succeeds and the fhandler has a real handle, a unique ID is assigned so `flock` on `dirfd` can distinguish duplicates.

`fdopendir` obtains a `cygheap_fdget` wrapper and delegates directly to `cfd->opendir(fd)`. `dirfd` checks the private directory cookie before exposing `__d_fd`.

`readdir_worker` validates the `DIR` cookie, initializes the output `dirent`, delegates to the fhandler, and synthesizes `.` and `..` when the fhandler returns `ENMFILE` before those entries were seen. It also computes missing inode numbers by combining the directory inode/hash with the entry name. The `..` entry receives a parent inode unless the directory is root.

`posix_getdents` validates fd, flags, and buffer size, creates the cached directory stream on first use, then repeatedly calls `readdir`. With `DT_FORCE_TYPE`, it calls `fstatat(..., AT_SYMLINK_NOFOLLOW)` when `d_type` is unknown.

`mkdir` and `rmdir` both strip trailing directory separators to match Linux behavior around symlink final components. They preserve a drive-root backslash for paths such as `x:\`. They use `PC_SYM_NOFOLLOW`, then reject empty names, already-existing or missing paths, dot final components, and finally call the fhandler operation.

## Dependencies

- Path conversion and fhandler construction: `path.h`, `fhandler.h`, `dtable.h`, `build_fh_name`.
- Descriptor lookup: `cygheap_fdget`, `cygheap`.
- Error handling: `cygerrno.h`, `set_errno`, structured exception wrappers.
- Inode/path hashing helpers: `readdir_get_ino`, `hash_path_name`, `isproc_dev`.
- Type forcing in `posix_getdents`: `fstatat`, `IFTODT`, `struct stat`.
- Temporary path storage: `tmp_pathbuf`.

## Integration Points

- Directory syscalls integrate with all concrete fhandler classes that override the directory virtual methods, especially disk-file and virtual `/proc` style handlers.
- `posix_getdents` stores directory iteration state inside the descriptor fhandler, so descriptor lifetime and directory stream lifetime interact.
- `mkdir` and `rmdir` rely on the path layer to classify symlinks, dot components, drive roots, existence, and directory-ness.
- `closedir_worker` optionally preserves the fd for `fdclosedir`, otherwise it closes the fd and frees all `DIR` allocations.

## Risks

- `readdir` directly uses `dir->__d_dirent` before validating the pointer; invalid `DIR *` is handled through structured exception guards, but misuse still relies on SEH-style recovery.
- Synthesized `d_ino` values are hash-based and can collide; callers expecting stable real filesystem inode semantics may be surprised on virtual or Windows-backed paths.
- `posix_getdents` mutates `src->d_type` in the `DIR` buffer when `DT_FORCE_TYPE` is requested, so the cached `dirent` contents can differ from raw fhandler output.
- `rewinddir` sets `EINVAL` even after a valid rewind path, apparently as diagnostic residue; callers should not inspect `errno` after successful void functions.
- The trailing-slash stripping behavior deliberately ignores a POSIX reading in favor of Linux compatibility, which is important for symlink edge cases.

## Test/Build Signals

- Build signals: this file requires the Cygwin-private `DIR` layout and fhandler method declarations to match; mismatches will fail compile at direct field/member access.
- Runtime tests should cover invalid `DIR *`, `dirfd`, `opendir` on files and missing paths, `fdopendir`, repeated `readdir`, `readdir_r` EOF handling, `posix_getdents` buffer sizing and `DT_FORCE_TYPE`, and `fdclosedir`.
- Path tests should include trailing slash handling, `.` final components, drive-root syntax, symlink final components, and root `..` inode behavior.
