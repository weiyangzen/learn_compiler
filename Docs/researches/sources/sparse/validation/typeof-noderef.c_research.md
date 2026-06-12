# Research: sources/sparse/validation/typeof-noderef.c

## Purpose

`sources/sparse/validation/typeof-noderef.c` is a Sparse validation fixture for `typeof` propagation of `noderef`.

## Important APIs and Data Structures

Important items include `int __noderef` objects and derived pointer types. Source-level items visible in the file include `__attribute__`, `test_noderef`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file uses derived noderef pointer types in assignments; the test is marked known-to-fail while documenting expected no-output behavior. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `typeof-noderef`; `check-command` is `sparse $file`; the fixture is marked `check-known-to-fail`; expected stderr is embedded between `check-error-start` and `check-error-end`.
