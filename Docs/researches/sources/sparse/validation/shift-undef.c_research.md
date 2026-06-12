# Research: sources/sparse/validation/shift-undef.c

## Purpose

`sources/sparse/validation/shift-undef.c` is a Sparse validation fixture for undefined shift diagnostics.

## Important APIs and Data Structures

Important items include `simple`, `compound`, `ok`, bitfields, and 64-bit helper write functions. Source-level items visible in the file include `simple`, `compound`, `ok`, `bf`, `hw_w32x2`, `hw_w64`, `hw_write`, `big`, `negative`, `struct bf`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file covers simple and compound shifts, unreachable branches, folded `(p & 0)` counts, bitfields, and a kernel-style high/low 64-bit split. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `shift too big or negative`; `check-command` is `sparse -Wno-decl $file`; expected stderr is embedded between `check-error-start` and `check-error-end`.
