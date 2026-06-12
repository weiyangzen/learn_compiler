# Research: sources/sparse/validation/sizeof-compound-postfix.c

## Purpose

`sources/sparse/validation/sizeof-compound-postfix.c` is a Sparse validation fixture for `sizeof` over compound-literal member access.

## Important APIs and Data Structures

Important items include `struct foo` and `(struct foo){...}.y`. Source-level items visible in the file include `a`, `struct foo`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file returns the size of a selected member from a compound literal to verify postfix expression handling. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `Handling of sizeof compound-literal . member`; `check-command` is `sparse $file`.
