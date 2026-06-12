# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/getgroups02.c

## Purpose

`getgroups02.c` is a basic smoke test for `getgroups(2)`. It calls `getgroups` with a fixed-size `gid_t` array and reports whether the call succeeds.

## Important APIs/Data Structures

- `TCID="getgroups02"` and `TST_TOTAL=1`.
- `GID_ARRAY_SIZE` defines the capacity passed to `getgroups`.
- Global or local `gidset` array receives group IDs.
- Main syscall: `getgroups(GID_ARRAY_SIZE, gidset)`.

## Control Flow

The program parses standard options, installs signal handling, and loops. Each iteration resets `Tst_count`, invokes `getgroups`, reports `TFAIL` with errno on `-1`, and reports the number of groups returned as `TPASS` when functional testing is active. Cleanup only performs harness cleanup and exit.

## Dependencies

The test depends on group-list APIs, `gid_t`, errno/string support, signal handling, and LTP harness headers.

## Integration Points

It provides simple supplementary-group retrieval coverage in the winsup API suite. More detailed validation is handled by `getgroups01.c`.

## Risks

If `GID_ARRAY_SIZE` is smaller than the actual number of groups, the call may fail even though the API is correct. The test does not inspect returned group IDs. Runtime group memberships can vary by user and environment.

## Test/Build Signals

Runtime `TPASS` prints the count returned by `getgroups`. `TFAIL` indicates syscall failure and includes errno. Build requires `getgroups`, `gid_t`, and LTP macros.
