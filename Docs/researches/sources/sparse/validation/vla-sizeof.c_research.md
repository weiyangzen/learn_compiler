# Research: sources/sparse/validation/vla-sizeof.c

## Purpose

`sources/sparse/validation/vla-sizeof.c` is a Sparse validation fixture for VLA sizeof over function-local and struct-local arrays.

## Important APIs and Data Structures

Important items include functions `vla_sizeof0/1/2` and `vla_inc`. Source-level items visible in the file include `vla_sizeof0`, `vla_sizeof1`, `vla_sizeof2`, `vla_inc`, `struct s`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file uses runtime array bounds in plain arrays and structs, then takes `sizeof` or increments a pointer to a variably sized struct. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `vla-sizeof.c`; `check-command` is `sparse $file`; the fixture is marked `check-known-to-fail`.
