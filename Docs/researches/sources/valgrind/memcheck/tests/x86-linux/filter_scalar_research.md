# Research: sources/valgrind/memcheck/tests/x86-linux/filter_scalar

## Purpose

`filter_scalar` normalizes x86 Linux scalar syscall test stderr by removing unstable source line numbers before applying the shared Memcheck stderr filter.

## Important APIs/Data Structures

The script is a shell pipeline using `sed "s/\\(scalar.c\\):[0-9]*)/\\1)/"` followed by `../filter_stderr "$@"`.

## Control Flow

Input flows through `sed`, which rewrites `scalar.c:<line>)` to `scalar.c)`, then through the parent stderr filter with forwarded arguments.

## Dependencies

It depends on `/bin/sh`, `sed`, and the parent `../filter_stderr` script.

## Integration Points

It is used by x86 Linux scalar syscall tests whose line numbers change easily and would otherwise cause large expected-output churn.

## Risks

The sed expression is specific to `scalar.c` formatting. If diagnostics change path or punctuation style, line numbers may leak through.

## Test/Build Signals

Success is stable scalar-test stderr with source line numbers removed and all other shared normalizations applied.
