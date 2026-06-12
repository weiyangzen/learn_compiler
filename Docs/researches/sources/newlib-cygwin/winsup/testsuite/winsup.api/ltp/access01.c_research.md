# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/access01.c

## Purpose
This LTP-style test performs basic positive coverage for `access(2)` using `F_OK`, `X_OK`, `W_OK`, and `R_OK` against a temporary file with broad permissions.

## Important APIs and Data Structures
- Test globals: `TCID = "access01"`, `TST_TOTAL`, external `Tst_count`, and `Fname[255]`.
- `struct test_case_t` in `main` defines the file, access mode, diagnostic string, and expected errno for each case.
- `setup()` prepares signal handling, temp directory, and test file.
- `cleanup()` performs harness cleanup, removes the temp directory, and exits.

## Control Flow
`main` builds four positive test cases and parses standard options through `parse_opts`. `setup` installs signal handling with `tst_sig`, resets umask, creates and enters a temp directory via `tst_tmpdir`, pauses if requested, creates `accessfile`, and chmods it to `06777`. The main loop uses `TEST_LOOPING`; each iteration resets `Tst_count`, calls `TEST(access(...))`, and reports `TFAIL` for unexpected failure or unexpected success where an error was expected. With functional testing enabled, successful positive cases report `TPASS`. `cleanup` runs `TEST_CLEANUP`, calls `tst_rmdir`, and exits through `tst_exit`.

## Dependencies
- POSIX APIs: `access`, `open`, `close`, `chmod`, `stat`, `chown`, `umask`, `getgid`.
- LTP headers `test.h` and `usctest.h`, including `TEST`, `TEST_LOOPING`, `TEST_PAUSE`, and cleanup macros.
- Helper modules `parse_opts.c`, `tst_sig.c`, `tst_tmpdir.c`, and `tst_res.c`.

## Integration Points
This file is a concrete consumer of the libltp harness in the winsup API tree. It demonstrates standard setup, loop, result, and cleanup flow for syscall tests.

## Risks
- It only covers successful access checks; negative errno cases are not present despite the `experrno` field.
- File mode `06777` can be affected by filesystem support for special bits, though the test does not fail if the final mode check does not match.
- Cygwin filesystem permission semantics can vary by mount options and underlying Windows ACLs.
- Cleanup is `noreturn`, so any caller expectations after cleanup are invalid.

## Test/Build Signals
- Expected output is four `TPASS` messages per loop when functional testing is enabled.
- Standard options from `parse_opts` can alter loop count, duration, pause, and functional reporting.
- Final status is determined by accumulated LTP result bits in `tst_exit`.
