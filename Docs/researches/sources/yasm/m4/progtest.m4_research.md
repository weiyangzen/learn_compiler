# Research: sources/yasm/m4/progtest.m4

## Purpose
Provides a generic macro for finding a program that passes a custom test.

## Important APIs/Data Structures
Defines `AM_PATH_PROG_WITH_TEST`.

## Control Flow
Determines path separator/executable test semantics, searches PATH for a named program, runs the supplied test expression, and assigns the configured variable.

## Dependencies
Autoconf shell logic and filesystem executable checks.

## Integration Points
Integrates PO/gettext tool discovery for `msgfmt`, `xgettext`, and `msgmerge`.

## Risks
Risk is shell quoting and PATH behavior on non-Unix hosts.

## Test/Build Signals
Signal is configure assigning the requested tool variable or fallback value.
