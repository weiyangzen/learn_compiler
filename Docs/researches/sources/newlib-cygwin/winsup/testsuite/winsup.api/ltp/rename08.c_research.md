# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/rename08.c

## Purpose
Verifies `rename()` fails with `EFAULT` for invalid old-path and new-path pointers.

## Important APIs/Data Structures
Uses `exp_enos[] = { EFAULT, 0 }` and `struct test_case_t TC[]` with `(fname, (char *)-1)`, `((char *)-1, fname)`, and `(NULL, NULL)` cases.

## Control Flow
`setup()` creates a temporary source file using external `do_file_setup()`. The loop iterates through invalid pointer cases, expects `rename()` to return `-1`, logs errno, and requires `TEST_ERRNO == EFAULT`.

## Dependencies
Depends on `rename`, invalid pointer fault handling in the kernel/libc boundary, temporary directories, LTP harness functions, and shared `do_file_setup(char *)`.

## Integration Points
Adds negative pointer-validation coverage for rename in the winsup LTP API group.

## Risks
Some implementations may return different errno values for `NULL` path pointers than for unmapped pointers. The `(char *)-1` assumptions are address-space dependent.

## Test/Build Signals
Expected pass output is `expected failure - errno = EFAULT`. Build/link requires the shared file setup helper.
