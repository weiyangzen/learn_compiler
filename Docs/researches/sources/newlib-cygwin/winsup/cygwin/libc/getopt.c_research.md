# Research: sources/newlib-cygwin/winsup/cygwin/libc/getopt.c

## Purpose

`getopt.c` implements Cygwin's BSD-derived `getopt`, `getopt_long`, and `getopt_long_only` parsers with GNU-compatible reset and long-option behavior.

## Important APIs/Data Structures

Public globals under `REPLACE_GETOPT` are `opterr`, `optind`, `optopt`, `optreset`, and `optarg`. Public functions are `getopt`, `getopt_long`, and `getopt_long_only`. Internal helpers are `getopt_internal`, `parse_long_options`, `permute_args`, and `gcd`. Parser flags include `FLAG_PERMUTE`, `FLAG_ALLARGS`, and `FLAG_LONGONLY`.

## Control Flow

`getopt_internal` normalizes reset state, evaluates `POSIXLY_CORRECT` and leading `+` or `-` in the options string, scans short options, dispatches long-option candidates, handles `--`, permutes non-options when enabled, and sets `optarg` for required or optional arguments. `parse_long_options` handles exact and abbreviated matches, ambiguity, `--name=value`, flag-setting options, and missing-argument reporting.

## Dependencies

Dependencies are standard C headers, `<getopt.h>`, `warnx`, `getenv`, `strchr`, `strncmp`, and Cygwin's `__INSIDE_CYGWIN__` exposure of getopt declarations.

## Integration Points

This file is the libc option parser used by Cygwin programs and by imported code expecting BSD/GNU option semantics. `getopt_long` and `getopt_long_only` both share the same internal state as `getopt`.

## Risks

Risks include global non-thread-safe parser state, mutation of `argv` during permutation, subtle reset compatibility when callers set `optind = 0`, and ambiguous long-option abbreviation behavior. Privileged programs rely on `getopt` not enabling permutation by default.

## Test/Build Signals

Build signals are symbol compatibility with `<getopt.h>` and no duplicate system getopt symbols. Tests should exercise POSIX mode, permutation, `--`, optional arguments, `-W` long-option dispatch, ambiguous prefixes, `optreset`, and leading `:` error-return behavior.
