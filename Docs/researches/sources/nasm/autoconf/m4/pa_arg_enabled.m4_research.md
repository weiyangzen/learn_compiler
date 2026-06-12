# Research: sources/nasm/autoconf/m4/pa_arg_enabled.m4

## Purpose
Convenience wrapper for options disabled by default and enabled with `--enable-*`.

## Important APIs/data structures
Defines `PA_ARG_ENABLED(option, helptext, enabled_action, disabled_action)`.

## Control flow
Delegates to `PA_ARG_BOOL` with default `no`.

## Dependencies
Requires `pa_arg_bool.m4`.

## Integration points
Used by optional configure features such as debug optimization, profiling, sanitizer, panic abort, warnings-as-errors, and suggestions.

## Risks
All non-`no` values enable the feature, including unusual strings.

## Test/build signals
Configure help should advertise `--enable-option`; default configure should skip enabled actions unless specified.
