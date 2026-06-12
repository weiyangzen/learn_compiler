# Research: sources/valgrind/none/tests/ppc64/filter_stderr

## Purpose

`filter_stderr` is the ppc64 directory-local stderr filter entry point. It delegates filtering to the parent directory's `../filter_stderr`, allowing ppc64 tests to use the shared Valgrind stderr normalization behavior while still referencing a local script path from this test directory.

## Important APIs and Data Structures

- The script has a POSIX shell shebang: `#! /bin/sh`.
- Its only command is `../filter_stderr`.
- It defines no shell functions, variables, arguments, or local filtering rules.

## Control Flow

Execution is linear: the shell starts the script and immediately runs the parent `filter_stderr` program or script. Because there are no arguments explicitly forwarded in this file, behavior depends on the surrounding harness invoking the script in the expected stdin/stdout filtering style rather than requiring local argument transformation.

## Dependencies

The file depends on `/bin/sh` and the existence/executability of `../filter_stderr` relative to `sources/valgrind/none/tests/ppc64`. It is registered in `Makefile.am` through `dist_noinst_SCRIPTS`, so distribution and local test execution both need the relative path to remain valid.

## Integration Points

The ppc64 test harness can name `none/tests/ppc64/filter_stderr` while sharing the implementation from the parent `none/tests` directory. This keeps architecture-specific test directories consistent without duplicating normalization logic.

## Risks

The script is fragile to directory layout changes because it relies on a single relative parent path. It also does not pass explicit `"$@"`; if the parent filter ever required command-line arguments from callers, this wrapper would need to change. Any failure in the parent filter surfaces as a ppc64 filter failure.

## Test/Build Signals

Build/distribution signal comes from `Makefile.am` including the script in `dist_noinst_SCRIPTS`. Runtime signal is that stderr normalization for ppc64 tests matches the parent filter's output and that executing this wrapper from the ppc64 test directory finds `../filter_stderr` successfully.
