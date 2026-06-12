# Research: sources/sparse/validation/sizeof-bool.c

## Purpose

`sources/sparse/validation/sizeof-bool.c` is a Sparse validation fixture for validity and warning behavior for `sizeof(_Bool)`.

## Important APIs and Data Structures

Important items include `sizeof(_Bool)` inside a returning function. Source-level items visible in the file include `a`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file evaluates the expression and expects only the explicit `_Bool` sizeof warning. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `sizeof(_Bool) is valid`; `check-command` is `sparse -Wsizeof-bool $file`; expected stderr is embedded between `check-error-start` and `check-error-end`.
