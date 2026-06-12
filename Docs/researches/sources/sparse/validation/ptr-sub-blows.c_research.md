# Research: sources/sparse/validation/ptr-sub-blows.c

## Purpose

`sources/sparse/validation/ptr-sub-blows.c` is a Sparse validation fixture for expensive pointer-subtraction diagnostics.

## Important APIs and Data Structures

Important items include `int *` operands and `struct s *` operands where `struct s` has a 12-byte, non-power-of-two size. Source-level items visible in the file include `ok`, `ko`, `struct s`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file subtracts pointers over scalar and struct element types so `-Wptr-subtraction-blows` can warn only on the costly struct case. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `ptr-sub-blows`; `check-command` is `sparse -Wptr-subtraction-blows $file`; expected stderr is embedded between `check-error-start` and `check-error-end`.
