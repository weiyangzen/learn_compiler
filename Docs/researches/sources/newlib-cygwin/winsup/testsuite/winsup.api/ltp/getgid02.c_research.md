# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/getgid02.c

## Purpose

`getgid02.c` is an effective-group-ID consistency test. Despite its filename, it calls `getegid()` and compares the value with another identity getter in functional-test mode.

## Important APIs/Data Structures

- `TCID="getgid02"` and `TST_TOTAL=1`.
- Main call: `TEST(getegid())`.
- Secondary call: `geteuid()` is used for comparison in the source.
- Harness state controls looping, functional mode, and reporting.

## Control Flow

After standard option parsing and setup, each loop invokes `getegid()` through `TEST`. A `-1` result is considered impossible and breaks the test. With functional testing enabled, it retrieves `geteuid()` and compares that value to the `getegid()` return, reporting pass or fail. Without functional testing, syscall success is enough.

## Dependencies

The file depends on credential getter APIs and the LTP harness. It uses signal setup and pause handling but no filesystem resources.

## Integration Points

It sits in the identity test group but has legacy naming and comparison behavior. It may reflect old LTP assumptions or a porting mistake, so it is useful for identifying historical test-suite quirks.

## Risks

Comparing effective GID to effective UID is suspicious and can fail on normal systems where UID and GID differ. The file header says it checks `getegid`, not `getgid`. This makes the test more of a legacy compatibility artifact than a reliable POSIX semantic check.

## Test/Build Signals

Build requires `getegid`, `geteuid`, and LTP macros. Runtime pass in functional mode means effective group ID numerically equals effective user ID in that environment; failure may indicate a test assumption issue rather than a runtime bug.
