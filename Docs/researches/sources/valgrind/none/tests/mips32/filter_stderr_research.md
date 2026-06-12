# Research: sources/valgrind/none/tests/mips32/filter_stderr

## Purpose
This shell script is the local stderr filter for MIPS32 `none` tests. It delegates filtering to the parent directory's shared `filter_stderr` script.

## Important APIs/Data Structures
- The shebang is `#! /bin/sh`.
- The only command is `../filter_stderr`, so this file has no local filtering rules of its own.

## Control Flow
When invoked by the test harness, the script starts a POSIX shell and executes the parent filter script. All stdin/stdout/stderr behavior is inherited from that delegated script.

## Dependencies
The script depends on `/bin/sh`, an executable `../filter_stderr`, and the test harness invoking it from the `sources/valgrind/none/tests/mips32` directory or another working directory where the relative path is valid.

## Integration Points
`Makefile.am` lists this script in `dist_noinst_SCRIPTS`, making it available to distributed tests without installing it. It standardizes stderr normalization for this subdirectory through the shared parent implementation.

## Risks
The relative path is the main fragility: running the script from an unexpected directory can fail to locate `../filter_stderr`. Any behavior changes in the parent filter affect this directory immediately.

## Test/Build Signals
Build/distribution success requires the script to be present. Test success depends on stderr being normalized consistently with expected `.stderr.exp` files, especially for signal-oriented tests such as `SignalException`.
