# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/setuid02.c

## Purpose
Runs the root-specific variant of the basic `setuid(2)` test, setting the process UID to its current real UID.

## Important APIs/Data Structures
Uses `uid`, `exp_enos[]`, root guard in `setup()`, and `TEST(setuid(uid))`.

## Control Flow
`setup()` creates a temporary directory, requires `geteuid() == 0`, and honors pause options. `main()` stores `uid=getuid()` before the loop, calls `setuid(uid)` each iteration, and reports pass or failure.

## Dependencies
Depends on root privileges, `getuid`, `geteuid`, `setuid`, temporary directories, signals, and LTP harness macros.

## Integration Points
Provides root-only credential coverage in the winsup LTP API test set.

## Risks
If root's real UID is not zero or if `setuid(uid)` drops privilege, subsequent iterations can behave differently. The test does not inspect final UID state.

## Test/Build Signals
Expected pass output reports successful `setuid` to the current real UID; unprivileged runs break with `Must be root for this test!`.
