# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/access03.c

## Purpose

This SGI-derived LTP test exercises `access(2)` error handling for invalid pathname pointers. It expects eight calls using either `(char *)-1` or `get_high_address()` and the modes `R_OK`, `W_OK`, `X_OK`, and `F_OK` to fail with `EFAULT`.

## Important APIs/Data Structures

The test uses `access`, `get_high_address`, `parse_opts`, `TEST`, `TEST_RETURN`, `TEST_ERRNO`, `TEST_EXP_ENOS`, `TEST_ERROR_LOG`, `tst_resm`, `tst_brkm`, `tst_tmpdir`, and `tst_rmdir`. `exp_enos` advertises `EFAULT` to the LTP errno logger.

## Control Flow

`main` parses LTP options, calls `setup`, registers expected errno values, then loops through eight explicit access calls. Each call logs errno on failure and, when functional testing is enabled, reports pass only when the return is `-1` and `errno == EFAULT`.

## Dependencies

It depends on `test.h`/`usctest.h`, standard errno/string/signal headers, and the harness-provided `get_high_address`. Runtime setup only needs a temporary directory.

## Integration Points

The file integrates with the winsup LTP syscall tests through `TCID = "access03"` and `TST_TOTAL = 8`. It probes Cygwin's user-pointer validation in the `access` path.

## Risks

`get_high_address()` semantics are platform-sensitive; an address that is not faulting on one runtime could alter results. `(char *)-1` relies on kernel/libc pointer validation rather than compile-time safety. The test does not validate normal `access` behavior.

## Test/Build Signals

Build success requires the LTP harness and an `access` declaration. Runtime success is eight `TPASS` outcomes with `EFAULT`; any success return or alternate errno indicates a pointer-validation regression or a harness/address-selection issue.
