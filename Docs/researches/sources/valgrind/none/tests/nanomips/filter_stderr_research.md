# Research: sources/valgrind/none/tests/nanomips/filter_stderr

## Purpose

`filter_stderr` is the nanoMIPS directory's stderr normalization wrapper. It delegates filtering to the parent none-test `filter_stderr` script.

## Important APIs/Data Structures

- The file is a POSIX shell script with `#! /bin/sh`.
- Its only command is `../filter_stderr`.
- It contains no functions, variables, or local filtering rules.

## Control Flow

When invoked by a `.vgtest` or the shared harness, the shell starts and executes `../filter_stderr`. The parent script performs the actual stderr transformation and its exit status becomes this wrapper's effective result.

## Dependencies

- Requires `/bin/sh`.
- Requires the parent directory's `filter_stderr` script to exist and be executable in the expected relative location.
- Depends on test execution from the nanoMIPS test directory or another working directory where `../filter_stderr` resolves correctly.

## Integration Points

- Listed in `Makefile.am` as `dist_noinst_SCRIPTS`, so it is distributed with the nanoMIPS tests.
- Used by nanoMIPS `.vgtest` files that need the same stderr filtering as the parent none-test suite.
- Avoids duplicating filter logic in the architecture-specific directory.

## Risks

- Relative-path delegation is fragile if the script is invoked from an unexpected working directory.
- Any behavior change in the parent filter immediately affects nanoMIPS tests.
- The wrapper has no error handling or `exec`, so shell invocation overhead and default shell error reporting apply.

## Test/Build Signals

- Build/distribution signal: Automake includes the script through `dist_noinst_SCRIPTS`.
- Runtime signal: stderr output is transformed exactly as by `../filter_stderr`.
- Failure signal: shell error such as `../filter_stderr: not found` if the relative dependency is missing or invoked from the wrong location.
