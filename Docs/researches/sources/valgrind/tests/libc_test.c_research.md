# Research: sources/valgrind/tests/libc_test.c

## Purpose
This probe checks whether the current C library is a requested known libc and optionally satisfies a minimum version.

## Important APIs/Data Structures
Important functions are `matches_version` and `go`. It uses `gnu_get_libc_version()` when `__GLIBC__` is defined and returns documented status codes for match, known mismatch, unknown libc, and usage error.

## Control Flow
`main` requires a libc name and optional version, calls `go`, and distinguishes known `glibc` mismatches from unknown names. Version parsing compares up to three numeric components.

## Dependencies
Depends on standard C headers and glibc's `<gnu/libc-version.h>` when available.

## Integration Points
Used by regression tests that are valid only on glibc or on glibc at/above a specific version.

## Risks
Only glibc is recognized. Version parsing assumes numeric `x.y.z` form and treats unknown actual version as non-match. `main` references `argv[2]` when `argc == 2`, relying on the conventional null sentinel.

## Test/Build Signals
Exit status is the main signal: 0 match, 1 known libc but insufficient/different, 2 unknown request, 3 usage error.
