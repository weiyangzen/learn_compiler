# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/dup02.c

## Purpose

This negative `dup(2)` test verifies that invalid file descriptors fail with `EBADF`. It covers `-1` and `1500`.

## Important APIs/Data Structures

`Fds[]` contains the invalid descriptor values. The test uses `dup`, `close` for defensive cleanup if a duplicate is unexpectedly returned, `TEST`, `TEST_ERRNO`, and LTP reporting macros.

## Control Flow

After setup, each loop iterates over `Fds`, calls `TEST(dup(Fds[ind]))`, and in functional mode passes only when the call failed with `EBADF`. If the call unexpectedly succeeds, it reports failure and closes the returned descriptor.

## Dependencies

It depends on descriptor validation in the Cygwin runtime and the LTP harness. A temp directory is created even though no file is needed.

## Integration Points

This is the winsup regression check for invalid-descriptor errno mapping in `dup`.

## Risks

`exp_enos` is `{0, 0}` rather than `{EBADF, 0}`, so harness errno-log expectations do not document the actual expected errno. Descriptor value `1500` may not be invalid on systems with very high descriptor limits, though closed descriptors should still fail.

## Test/Build Signals

Passing output shows both invalid inputs returning `-1` with `EBADF`. Any successful duplicate is a severe descriptor-table validation issue.
