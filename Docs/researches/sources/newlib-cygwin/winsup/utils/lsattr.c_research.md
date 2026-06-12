# Research: sources/newlib-cygwin/winsup/utils/lsattr.c

## Purpose

`lsattr.c` implements Cygwin's `lsattr` utility for listing Windows-backed filesystem attributes exposed as Cygwin `FS_*_FL` flags. It supports short and long output, directory listing, hidden-file inclusion, recursion, and header suppression.

## Important APIs and Data Structures

The `supp_flag[]` table maps each supported `FS_*_FL` bit to a single-character display and long display name. Global option flags `Ropt`, `aopt`, `dopt`, `lopt`, and `nopt` control recursion, hidden entries, directory handling, long output, and headers.

Attribute reads go through `open` plus `ioctl(fd, FS_IOC_GETFLAGS, &flags)`. Directory traversal uses `opendir`, `readdir`, `lstat`, and `stpcpy` path assembly.

## Control Flow

`main` parses options, defaults to the current directory when no file is supplied, and processes each path. If a path is a directory and `--directory` is not set, it prints a directory header unless suppressed and calls `lsattr_dir`; otherwise it calls `lsattr` for regular files and directories.

`lsattr` opens a path, fetches flags, closes the descriptor, and prints either `print_short` or `print_long`. `lsattr_dir` walks directory entries, filters dot-prefixed entries unless `--all` is set, lists regular files and directories, and recurses into subdirectories when `-R` is active while avoiding `.` and `..`.

## Dependencies

The file depends on Cygwin filesystem flag ioctls from `<cygwin/fs.h>`, POSIX directory/stat APIs, `getopt_long`, and Cygwin version macros.

## Integration Points

`lsattr` is the read-side companion to `chattr`; their flag characters and meanings must stay aligned for user workflows. The output format is user- and script-visible, especially the short fixed-position flag string.

## Risks

The short output uses `r` for both read-only and reparse flags, so consumers must rely on position, not character uniqueness. Recursive header printing inside `lsattr_dir` prints the parent path before descending into a subpath, which should be verified against intended output. Path assembly assumes `NAME_MAX` is sufficient for each directory entry.

## Test and Build Signals

Build checks require Cygwin `FS_IOC_GETFLAGS` support. Behavioral tests should cover files and directories, `--directory`, `--all`, short and long formats, recursion, `--no-headers`, unsupported file types, hidden/dot entries, and consistency with `chattr` after setting flags.
