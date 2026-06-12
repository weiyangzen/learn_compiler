# Research: sources/valgrind/tests/os_test.c

## Purpose
This probe checks whether the configured Valgrind build targets a requested operating system and, for Linux, optionally a minimum kernel version.

## Important APIs/Data Structures
Important structures are `all_OSes` and functions `matches_version` for Linux and `go(OS, min_version)`. Recognized OS names are `linux`, `darwin`, `solaris`, `freebsd`, and `illumos`.

## Control Flow
`main` parses an OS name and optional version, calls `go`, then scans `all_OSes` to distinguish known nonmatching OS names from unknown ones.

## Dependencies
Depends on standard C APIs, `/proc/sys/kernel/osrelease` for Linux version checks, and Valgrind `VGO_*` OS macros from configuration.

## Integration Points
Used directly and through `platform_test` for regression-test selection by OS.

## Risks
Linux version parsing requires three numeric components and may fail on unusual release strings. Solaris builds intentionally match both `solaris` and `illumos`.

## Test/Build Signals
Exit status is the signal: 0 match, 1 known OS but not this build/version, 2 unknown OS, 3 usage error.
