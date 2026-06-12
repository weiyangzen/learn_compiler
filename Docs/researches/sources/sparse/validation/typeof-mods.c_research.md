# Research: sources/sparse/validation/typeof-mods.c

## Purpose

`sources/sparse/validation/typeof-mods.c` is a Sparse validation fixture for modifier preservation in `typeof`.

## Important APIs and Data Structures

Important items include `const`, `volatile`, `restrict`, `_Atomic`, `bitwise`, `static`, TLS, and `nocast` cases. Source-level items visible in the file include `__attribute__`, `test_spec`, `test_const`, `test_volatile`, `test_restrict`, `test_atomic`, `test_bitwise`, `test_static`, `test_tls`, `test_nocast`. The embedded `check-*` block is also part of the test API because `validation/test-suite` parses it.

## Control Flow

The control flow is intentionally small: the file redeclares variables and pointers through `typeof(obj)`, `typeof(ptr)`, and `typeof(*ptr)` to ensure modifiers are retained or ignored appropriately. The validation harness then runs the configured command, captures stdout/stderr, and compares them with the embedded expectations.

## Dependencies

It depends on Sparse's validation harness and the compiler/checker named by the embedded `check-command`; no project files outside this listed fixture are needed beyond standard Sparse builtins and attributes.

## Integration Points

It integrates with `sources/sparse/validation/test-suite`, which discovers `*.c` fixtures, parses `check-name`, `check-command`, expected output, known-failure, architecture, and timeout tags, and runs the selected Sparse helper.

## Risks

The main risk is diagnostic drift: line numbers, wording, warning classes, or constant-folding behavior can change even when the C snippet still parses. For known-failure fixtures, an unexpected pass is also meaningful and should be reviewed.

## Test and Build Signals

`check-name` is `typeof-mods`; `check-command` is `sparse $file`; expected stderr is embedded between `check-error-start` and `check-error-end`.
