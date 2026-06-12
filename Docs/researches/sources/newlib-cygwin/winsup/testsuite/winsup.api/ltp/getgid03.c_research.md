# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/getgid03.c

## Purpose

`getgid03.c` is a functional consistency test for `getgid(2)`. It checks the returned real group ID against another identity value captured at runtime.

## Important APIs/Data Structures

- Source `TCID` is `"getgid01"` even though the file is `getgid03.c`; `TST_TOTAL=1`.
- Main call: `TEST(getgid())`.
- Secondary call: the source uses `getuid()` for comparison.
- Harness macros provide loop, functional-test, and result control.

## Control Flow

The test parses options, installs signal handling, and loops. It calls `getgid()` via `TEST`. A `-1` return is treated as a broken impossible condition. In functional mode it calls `getuid()` and compares the numeric UID with the GID returned by `getgid()`, reporting failure if they differ and pass if they match. Cleanup exits through the harness.

## Dependencies

The file depends on user/group identity getters, signal handling, and LTP harness definitions.

## Integration Points

It is part of the credential getter subset but contains a legacy or questionable cross-credential comparison. Its behavior is relevant when interpreting winsup LTP results because failure may reflect test design rather than Cygwin runtime failure.

## Risks

Comparing real GID to real UID is not a POSIX correctness requirement and will fail for users whose UID and GID differ. The `TCID` mismatch can mislabel results. The test does not independently know the expected group ID.

## Test/Build Signals

Runtime pass in functional mode requires `getgid() == getuid()`. Nonfunctional mode only requires syscall success. Build requires `getgid`, `getuid`, and LTP harness symbols.
