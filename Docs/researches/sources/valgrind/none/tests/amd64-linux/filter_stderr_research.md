# Research: sources/valgrind/none/tests/amd64-linux/filter_stderr

## Purpose
Composes common stderr normalization filters for AMD64 Linux platform tests.

## Important APIs/Data Structures
The script resolves its directory with `dirname $0`, then pipes stdin through `../../../tests/filter_stderr_basic` and `../../../tests/filter_addresses`.

## Control Flow
Input is processed by the basic Valgrind stderr filter first, then by address normalization. Output is written to stdout for comparison by the test harness.

## Dependencies
Depends on `/bin/sh`, `dirname`, and the two shared filter scripts at the expected relative paths.

## Integration Points
Distributed by `amd64-linux/Makefile.am` and referenced by Linux AMD64 `.vgtest` files to share normalization behavior with broader Valgrind tests.

## Risks
Relative paths assume tests run from the expected source/build layout. Any change in shared filter semantics affects all platform tests using this wrapper.

## Test/Build Signals
Stable filtered stderr should remove common Valgrind noise and variable addresses. Missing shared filters produce shell errors and test diffs.
