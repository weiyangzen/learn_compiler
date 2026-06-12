# Research: sources/valgrind/memcheck/tests/ppc64/filter_stderr

## Purpose

`ppc64/filter_stderr` delegates ppc64 stderr normalization to the shared parent Memcheck filter.

## Important APIs and Data Structures

The script contains no data declarations. It forwards every argument with `"$@"` to `../filter_stderr`.

## Control Flow

The shell starts, runs the parent filter script, and returns its exit status to the test harness.

## Dependencies

It depends on `/bin/sh` and the parent `filter_stderr` script being available relative to the ppc64 directory.

## Integration Points

The wrapper lets ppc64 `.vgtest` files name a local filter while sharing normalization behavior with the rest of the Memcheck tests.

## Risks

Relative-path assumptions and executable permissions are the practical risks. Changes to the parent filter can change ppc64 stderr comparisons globally.

## Test and Build Signals

Signals are successful script execution during `.vgtest` runs and stderr output that matches ppc64 expected files after parent filtering.
