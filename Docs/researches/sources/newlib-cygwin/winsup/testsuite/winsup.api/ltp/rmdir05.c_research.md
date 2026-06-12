# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/rmdir05.c

## Purpose
Exercises `rmdir()` error and success behavior, including current-directory removal, invalid path pointers, and successful removal of a normal directory.

## Important APIs/Data Structures
Uses global `struct stat stat_buf`, `dir_name[256]`, external `get_high_address()`, and conditional branches for SGI, Linux, Cygwin, and CRAY expectations.

## Control Flow
`setup()` creates a temporary directory and `dir1`, optionally creates linked-directory state on CRAY, and names a unique directory. The loop tests `rmdir(".")`, conditionally handles `dir1/.` and linked-directory cases, calls `rmdir((char *)-1)`, calls `rmdir(get_high_address())`, then creates and removes `dir_name`.

## Dependencies
Depends on `rmdir`, `mkdir`, `stat`, platform errno behavior (`EBUSY`, `ENOTEMPTY`, `EINVAL`, `EFAULT`, `EMLINK`), `get_high_address()`, temporary directories, and LTP helpers.

## Integration Points
This is the deeper functional rmdir regression in the winsup API LTP set, explicitly adapting legacy UNIX expectations to Linux/Cygwin behavior.

## Risks
The Cygwin/Linux check uses bitwise `TEST_ERRNO & (EBUSY | ENOTEMPTY)` rather than equality, which can accidentally pass unrelated errno values sharing bits. Invalid pointer errno behavior is platform-sensitive.

## Test/Build Signals
Expected signals are pass messages for refusing to remove `.`, `EFAULT` on invalid addresses, and successful removal of `dir_name`; several platform-specific cases may report `TCONF`.
