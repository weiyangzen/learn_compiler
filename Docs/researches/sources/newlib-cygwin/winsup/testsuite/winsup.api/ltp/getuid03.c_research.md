# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/getuid03.c

## Purpose
This file provides a functional check for `getuid()` by verifying that the real UID returned by the syscall maps back to the same UID through `getpwuid()`.

## Important APIs/Data Structures
The important APIs are `getuid()`, `getpwuid()`, `parse_opts`, `TEST`, and the LTP reporting functions. The primary data structure is `struct passwd`, with `pw_uid` compared to `TEST_RETURN`. Harness identifiers are `TCID="getuid01"` and `TST_TOTAL=1`.

## Control Flow
The test parses options, performs setup, and loops through `TEST_LOOPING`. Each iteration resets the test counter, calls `TEST(getuid())`, and treats negative return as broken. Functional mode looks up the returned UID with `getpwuid`, failing on missing entries or UID mismatches and passing on a match. Nonfunctional mode reports success after a nonnegative syscall result.

## Dependencies
Dependencies are `<pwd.h>`, `<errno.h>`, `test.h`, and `usctest.h`. Runtime dependencies include working process credential reporting and a user database visible to `getpwuid`.

## Integration Points
This test validates the path between Cygwin's real UID implementation and the libc passwd lookup path. It complements the simpler `getuid01.c` by checking identity consistency instead of just nonfailure.

## Risks
The file's header and `TCID` identify it as `getuid01`, not `getuid03`, which may blur test logs. Functional failure can reflect missing passwd configuration rather than a broken `getuid()` syscall.

## Test/Build Signals
Expected pass is a message that `getuid()` and `getpwuid()` values match. Build requires LTP harness headers and user-account lookup declarations.
