# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/rmobj.c

## Purpose
`rmobj` recursively removes a filesystem object. It is used by test cleanup code to delete temporary directories and their contents.

## Important APIs and Data Structures
- `rmobj(char *obj, char **errmsg)` returns `0` on success and `-1` on failure.
- Uses `struct stat` from `lstat` to distinguish directories from other objects.
- Uses `DIR` and `struct dirent` to walk directories.
- A static `err_msg[1024]` stores the latest error text returned through `errmsg`.

## Control Flow
The function first calls `lstat`. Non-directories are removed with `unlink`. Directories are protected against removing `/`, then opened with `opendir`; if opening fails, it attempts a direct `rmdir`. For each directory entry except `.` and `..`, it builds `obj/name` and recursively calls `rmobj`. After successful child cleanup, it stats the directory again and removes it with `unlink` if the link count is at least 3, otherwise with `rmdir`.

## Dependencies
- Standard filesystem headers: `<dirent.h>`, `<sys/stat.h>`, `<unistd.h>`, `<limits.h>`, `<errno.h>`.
- Local `rmobj.h`.
- `PATH_MAX` bounds the stack buffer for child paths.

## Integration Points
`tst_tmpdir.c` calls this function from `tst_rmdir()` to clean up test directories. The error-message pointer integrates with LTP warning reporting without requiring callers to format errno details themselves.

## Risks
- `sprintf(dirobj, "%s/%s", ...)` can overflow if paths approach `PATH_MAX`.
- The static error buffer is overwritten by nested calls and is not thread-safe.
- The link-count heuristic for choosing `unlink` on directories is unusual and platform-dependent; POSIX generally expects `rmdir` for directories.
- Recursive cleanup can follow directory trees very deeply and has no cycle handling beyond `lstat` and skipping `.`/`..`.

## Test/Build Signals
- There is no local unit-test main.
- Runtime signals are caller-visible return values and error strings; in this tree, failures surface as `TWARN` from `tst_rmdir`.
