# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/rename10.c

## Purpose
Checks `rename()` failure paths for an overlong destination name and a destination path with a nonexistent directory component.

## Important APIs/Data Structures
Uses long string `badmname`, `exp_enos[] = { ENAMETOOLONG, ENOENT, 0 }`, and `struct test_case_t TC[]` mapping source/destination pairs to expected errnos.

## Control Flow
`setup()` creates a temporary source file and constructs a missing directory path for `mname`. The loop calls `rename()` for each case, expects `-1`, logs errno, and validates `ENAMETOOLONG` or `ENOENT`.

## Dependencies
Depends on `rename`, name-length enforcement, path lookup, temporary directories, LTP reporting, and external `do_file_setup(char *)`.

## Integration Points
Provides pathname error coverage for Cygwin/newlib rename behavior in the LTP suite.

## Risks
Maximum filename length varies by filesystem, so `badmname` must exceed the active limit to produce `ENAMETOOLONG`. Some path resolution orders can produce different errnos.

## Test/Build Signals
Pass output reports expected failures with `ENAMETOOLONG` and `ENOENT`. Build requires errno constants and the shared setup helper.
