# Research: sources/sparse/validation/restrict.c

## Purpose

`sources/sparse/validation/restrict.c` is a Sparse validation fixture for `restrict` qualifier typing.

## Important APIs and Data Structures

Important items include restricted pointers, typedefs, parameters, and return values. Source-level items visible in the file include `f00`, `f01`, `f02`, `f03`, `foo`, `ref`, `bar`, `baz`, `typeof`, `type`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file exercises assignments and calls where `restrict` should affect pointer type compatibility without leaking to unrelated declarators. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `restrict qualifier`; `check-command` is `sparse -Wno-decl $file`; expected stderr is embedded between `check-error-start` and `check-error-end`.
