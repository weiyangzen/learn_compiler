# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/getpgid02.c

## Purpose

`getpgid02.c` verifies `getpgid(2)` error handling for nonexistent process IDs. It expects `ESRCH` for a negative PID and for a dynamically selected unused positive PID.

## Important APIs/Data Structures

- Source `TCID` is `"getpgid01"` while the file is `getpgid02.c`; `TST_TOTAL=2`.
- `BADPID=-99` and global `pgid_0`, `pgid_1`.
- `exp_enos[]={ESRCH, 0}`.
- `struct test_case_t` maps a PID pointer to expected errno.
- Setup searches downward from `getpid() - 1` using `kill(pid, 0)` until `errno == ESRCH`.

## Control Flow

Setup installs signal handling, pauses if requested, assigns `pgid_0=-99`, and finds an unused positive PID for `pgid_1`. The loop iterates both test cases and calls `TEST(getpgid(*TC[i].id))`. Unexpected success fails. A `-1` return with `ESRCH` passes; any other errno fails.

## Dependencies

The test depends on `getpgid`, `kill(pid, 0)` existence probing, `ESRCH`, errno behavior, and the LTP harness.

## Integration Points

It is the negative counterpart to `getpgid01.c`, checking Cygwin's process lookup error mapping.

## Risks

The unused PID found during setup could be reused before the test call, especially on busy systems. The `TCID` mismatch can confuse test aggregation. Negative PID semantics for `getpgid` are platform-defined enough that historical expectations may differ.

## Test/Build Signals

Runtime pass requires `getpgid` to fail with `ESRCH` for both selected IDs. Build requires `getpgid`, `kill`, `ESRCH`, and LTP macros.
