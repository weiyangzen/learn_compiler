# Research: sources/nasm/autoconf/m4/pa_csym.m4

## Purpose
Converts arbitrary strings into C preprocessor symbol fragments without compacting underscores.

## Important APIs/data structures
Defines `PA_CSYM(prefix, string)`. It uppercases, removes spaces, converts `+` to `X`, inserts an underscore before leading digits, and maps non-symbol characters to underscores.

## Control flow
Pure m4 substitution pipeline using `m4_bpatsubsts`.

## Dependencies
Uses m4 string functions.

## Integration points
Used by feature probes such as `PA_HAVE_FUNC` to create `HAVE_*` macro names from function or header names.

## Risks
Different input strings can still collide after sanitization. It intentionally differs from `PA_SYM` by preserving repeated underscores.

## Test/build signals
Generated `config.h` macro names should be valid C identifiers and match later source checks.
