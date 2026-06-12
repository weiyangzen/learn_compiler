# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fchdir01.c

## Purpose

This functional `fchdir(2)` test creates a directory, opens it, changes the current directory by descriptor, and verifies that the final path basename is the target directory name.

## Important APIs/Data Structures

Important APIs are `mkdir`, `open`, `fchdir`, `getcwd`, `strsep`, `strcmp`, `chdir`, `rmdir`, and LTP macros. `TEST_DIR` is `"alpha"` and `fd` stores the opened directory descriptor.

## Control Flow

`setup` enters a temporary directory. Each loop records the current directory, creates `alpha`, opens it read-only, calls `TEST(fchdir(fd))`, and if successful calls `check_functionality`. That helper gets cwd, strips path components with `strsep`, and compares the last component with `alpha`. The loop then `chdir("..")` and removes `alpha`.

## Dependencies

It depends on directory descriptors being openable with `O_RDONLY`, `fchdir` support, `getcwd`, and mutable temporary directories.

## Integration Points

This validates Cygwin's descriptor-to-current-directory transition and cwd reporting after `fchdir`.

## Risks

`fd` is not closed per iteration, so repeated loops can leak directory descriptors until cleanup closes only the latest value. The basename parsing with `strsep` is sensitive to trailing slashes or unusual paths.

## Test/Build Signals

Passing output is `fchdir01 call succeeded` after cwd basename matches `alpha`. Setup failures isolate directory creation/opening rather than `fchdir`.
