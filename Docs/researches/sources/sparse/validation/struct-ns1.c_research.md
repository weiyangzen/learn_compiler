# Research: sources/sparse/validation/struct-ns1.c

## Purpose

`sources/sparse/validation/struct-ns1.c` is a Sparse validation fixture for separate struct/enum namespace behavior.

## Important APIs and Data Structures

Important items include forward enum tags, forward struct tags, local struct definitions. Source-level items visible in the file include `f`, `enum Foo`, `struct Foo`, `struct namespaces`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file uses same tag spellings in different scopes to ensure incomplete and local definitions resolve independently. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `struct namespaces #1`; `check-command` is `sparse $file`.
