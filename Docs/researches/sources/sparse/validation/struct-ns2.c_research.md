# Research: sources/sparse/validation/struct-ns2.c

## Purpose

`sources/sparse/validation/struct-ns2.c` is a Sparse validation fixture for function-parameter struct tag scope.

## Important APIs and Data Structures

Important items include `struct Bar` declared in a function parameter list. Source-level items visible in the file include `g`, `h`, `struct Bar`, `struct not`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file uses the parameter-list tag outside its scope to document expected incomplete-type diagnostics. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `struct not in scope`; `check-command` is `sparse $file`; the fixture is marked `check-known-to-fail`; expected stderr is embedded between `check-error-start` and `check-error-end`.
