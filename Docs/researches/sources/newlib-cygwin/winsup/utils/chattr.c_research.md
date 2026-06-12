# Research: sources/newlib-cygwin/winsup/utils/chattr.c

## Purpose

`chattr.c` implements Cygwin's `chattr` utility for changing Windows-backed file attributes exposed through Cygwin's Linux-style filesystem flag interface. It accepts `+`, `-`, and `=` mode expressions, applies them to files or directories, and optionally recurses into directory trees.

## Important APIs and Data Structures

The central data model is the `supp_flag[]` table, which maps Cygwin `FS_*_FL` bits from `<cygwin/fs.h>` to mode characters and human-readable names. The global `add`, `del`, `set`, and `set_used` variables accumulate parsed mode operations, while `Ropt`, `Vopt`, and `fopt` hold command-line option state.

The implementation uses `open`, `lstat`, `opendir`, `readdir`, and `ioctl`. Attribute reads and writes go through `FS_IOC_GETFLAGS` and `FS_IOC_SETFLAGS`, making this utility dependent on Cygwin's filesystem ioctl contract rather than directly calling Win32 file attribute APIs.

## Control Flow

`main` first parses non-mode options with `getopt_long`, then manually scans remaining arguments for leading `+`, `-`, or `=` mode strings. `get_flags` validates each mode character against `supp_list`, rejects unsupported entries with no writable name, and folds the requested flags into the correct global mask.

After `sanity_check` rejects empty, mixed `=`, or contradictory `+`/`-` requests, `main` validates each path with `lstat`. Regular files and directories are passed to `chattr`; directories are also passed to `chattr_dir` when `-R` is enabled. `chattr` opens the path, reads current flags, computes the replacement mask, optionally prints verbose output, and writes the new mask only when it differs. `chattr_dir` walks entries, skips `.` and `..`, applies attributes to regular files and directories, and recurses into subdirectories when requested.

## Dependencies

This file depends on POSIX-like Cygwin libc calls, `getopt_long`, directory traversal APIs, `<sys/ioctl.h>`, and Cygwin-specific `<cygwin/fs.h>` and `<cygwin/version.h>`. Version output derives from `CYGWIN_VERSION_DLL_*` macros and `__DATE__`.

## Integration Points

The key integration point is Cygwin's file flag ioctl layer. `chattr` and `lsattr` share the same conceptual flag table, so user-visible mode characters must stay aligned between the two utilities. The recursive traversal expects Cygwin path semantics and uses `lstat`, so symlink handling follows Cygwin's POSIX view rather than raw Win32 behavior.

## Risks

`fopt` is parsed but not used to suppress error messages, so the advertised `--force` behavior is not implemented in this file. Recursive path construction allocates `strlen(path) + NAME_MAX + 2`, assuming directory entry names fit `NAME_MAX`. The flag table uses `r` for both read-only and reparse internally, but `get_flags` rejects entries whose string name is `NULL`, so reparse cannot be set by users. Any change to Cygwin's `FS_*_FL` layout must preserve the mapping order used by `supp_list`.

## Test and Build Signals

Build coverage requires compiling against Cygwin headers that provide `FS_IOC_GETFLAGS`, `FS_IOC_SETFLAGS`, and the `FS_*_FL` constants. Useful behavioral checks include invalid mode syntax, contradictory `+` and `-` modes, `=` replacement, verbose output, directory recursion, and attempts to change unsupported file types.
