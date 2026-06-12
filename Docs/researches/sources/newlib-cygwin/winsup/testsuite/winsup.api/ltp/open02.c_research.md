# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/open02.c

## Purpose
Verifies that opening a nonexistent file without `O_CREAT` fails with `ENOENT`.

## Important APIs/Data Structures
Uses `pfilname` for a per-process filename, `exp_enos[] = { ENOENT, 0 }`, and LTP helpers `TEST_EXP_ENOS()`, `TEST(open(...))`, and `TEST_ERROR_LOG()`.

## Control Flow
`main()` parses options, calls `setup()`, registers expected errnos, and loops over `open(pfilname, O_RDWR, 0444)`. Any nonnegative return is a failure because the file should not exist. A `-1` return is accepted only if `TEST_ERRNO` is `ENOENT`.

## Dependencies
Depends on `open`, `umask`, `getpid`, temporary-directory management, `errno`, and LTP headers.

## Integration Points
Integrates with the Cygwin syscall tests as negative coverage for file creation semantics and harness errno logging.

## Risks
The filename must remain absent in the temporary directory; any stale file or concurrent collision would invalidate the expected `ENOENT`. The mode argument is irrelevant without `O_CREAT` but present in the call.

## Test/Build Signals
Expected pass message is that `open` returned `ENOENT`. Build signals include `sys/fcntl.h` definitions for `O_RDWR` and `ENOENT`.
