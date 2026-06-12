# Research: sources/make/src/vmsify.c

## Purpose

`vmsify.c` converts pathnames between Unix-style and OpenVMS-style syntax. It is used when make must pass filenames to DCL, RMS, or VMS-specific filesystem operations.

## Important APIs and Data Structures

- `vmsify(const char *name, int type)` converts Unix-like input to VMS syntax. `type` selects full path, directory name, or filename-without-directory behavior.
- `unixify(const char *name)` converts VMS-style directory syntax to a Unix-like path.
- Internal `copyto()` copies path components while translating dots to underscores where VMS directory syntax requires it.
- Internal `trnlog()` translates VMS logical names via `lib$sys_trnlog()`.
- `enum namestate` tracks whether the converter is inside device, directory, dot, closed, or done states.

## Control Flow

`vmsify()` first handles pass-through cases for VMS logical/device syntax, dollar-containing names without slashes, and already bracketed VMS directory syntax. Otherwise it runs a state machine over Unix path forms such as `.`, `..`, `/`, `//device`, absolute paths, relative paths, trailing slashes, and nested directories. It uses current working directory and logical-name translation to resolve root/device behavior, emits `[000000]`, `[.dir]`, `.dir`, or file components depending on `type`, and stores the result in a static buffer.

`unixify()` short-circuits names already containing `/`, then converts `dev:[dir1.dir2]file`-style syntax into `//dev/dir1/dir2/file`-style output, normalizing `[]`, `[-]`, and `[.]` prefixes.

## Dependencies

The file depends on `makeint.h`, C string/ctype APIs, and, on VMS, `<unixlib.h>`, `<jpidef.h>`, `<descrip.h>`, `<uaidef.h>`, `<ssdef.h>`, `<starlet.h>`, and `<lib$routines.h>`. It calls `getcwd()` and VMS logical-name translation routines.

## Integration Points

`vmsjobs.c` uses `vmsify()` for append-redirection filenames. VMS directory and command paths rely on these conversions when make bridges Unix-like makefile syntax and DCL/RMS syntax. `vmsdir.h` also declares `vmsify()`.

## Risks

Both public functions return static buffers, making results non-reentrant and easily overwritten by nested calls. The conversion state machine is dense and handles many legacy VMS pathname edge cases; small edits can break `..`, root, logical-name, or trailing slash semantics. Fixed 512-byte buffers can truncate or overflow if assumptions change. `showall()` appears to return the advanced pointer rather than the static buffer, but it is not used in this subset.

## Test and Build Signals

Signals include VMS path conversion tests for all documented cases in the comment table, logical-name roots, current-directory and parent-directory handling, ODS/case-insensitive builds, append-redirection filenames, and round-trip checks with `unixify()` where semantics permit.
