# Research: sources/sparse/validation/repeat.h

## Purpose

`sources/sparse/validation/repeat.h` is a Sparse validation fixture for preprocessor repetition helpers for validation tests.

## Important APIs and Data Structures

Important items include `R0` through `R20`, `REPEAT_`, and `REPEAT2` token-pasting macros. Source-level items visible in the file include `R0`, `R1`, `R2`, `R3`, `R4`, `R5`, `R6`, `R7`, `R8`, `R9`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file expands a callback macro across generated suffixes, giving other tests a compact way to synthesize many declarations. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends only on the C preprocessor token-pasting and macro-expansion rules used by validation sources that include this helper.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `repeat.h`; `check-command` is `sparse $file`.
