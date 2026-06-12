# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/setgroups01.c

## Purpose
Tests privileged `setgroups(2)` by reapplying the current supplementary group list.

## Important APIs/Data Structures
Uses `len = NGROUPS`, `gid_t list[NGROUPS]`, `getgroups(len, list)`, and `TEST(setgroups(len, list))`.

## Control Flow
`setup()` installs signals, requires `geteuid() == 0`, captures the current supplementary groups with `getgroups()`, and pauses if requested. The loop calls `setgroups()` with the captured list and reports pass on success.

## Dependencies
Depends on root privileges, `getgroups`, `setgroups`, `NGROUPS`, `gid_t`, `grp.h`, and LTP harness behavior.

## Integration Points
Provides root-only supplementary group coverage in the winsup LTP credential tests.

## Risks
The fixed `NGROUPS` capacity may not match runtime group-list limits on all systems. Running unprivileged breaks the test by design.

## Test/Build Signals
Expected pass output reports `setgroups(<len>, list) returned 0`. Build requires group APIs and `NGROUPS`.
