# Research: sources/nasm/autoconf/m4/pa_arg_bool.m4

## Purpose
Creates boolean `--enable-*` or `--disable-*` Autoconf options with default-aware action hooks.

## Important APIs/data structures
Defines `PA_ARG_BOOL(option, helptext, default, enabled_action, disabled_action)`.

## Control flow
Chooses whether help text advertises `--enable` or `--disable` based on the default, parses `enableval`, defaults it when absent, then runs enabled or disabled action blocks.

## Dependencies
Uses `AC_ARG_ENABLE`, `AS_HELP_STRING`, `m4_case`, and shell `test`.

## Integration points
Base macro for `PA_ARG_ENABLED` and `PA_ARG_DISABLED`, used by configure options for debug, profiling, GC, LTO, sanitizer, panic behavior, and warnings.

## Risks
Any value other than `no` is treated as enabled. Callers needing strict yes/no validation would need extra checks.

## Test/build signals
`./configure --help` should show the correct option polarity, and configure runs with explicit enable/disable values should choose the intended action branch.
