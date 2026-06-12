# Research: sources/nasm/autoconf/m4/pa_arg_disabled.m4

## Purpose
Convenience wrapper for options enabled by default and disabled with `--disable-*`.

## Important APIs/data structures
Defines `PA_ARG_DISABLED(option, helptext, disabled_action, enabled_action)`.

## Control flow
Delegates to `PA_ARG_BOOL` with default `yes`, swapping action arguments to match disabled/enabled caller order.

## Dependencies
Requires `pa_arg_bool.m4`.

## Integration points
Used for default-on features such as debug symbol style, GC support, pedantic warnings, and PDF compression behavior.

## Risks
Action argument order differs from `PA_ARG_BOOL`, so misuse can invert feature behavior.

## Test/build signals
Configure help should advertise `--disable-option`, and default configure should run the enabled branch.
