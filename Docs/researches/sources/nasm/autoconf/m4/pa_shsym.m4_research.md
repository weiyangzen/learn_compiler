# Research: sources/nasm/autoconf/m4/pa_shsym.m4

## Purpose
Converts arbitrary strings into shell-safe variable fragments without compacting underscores.

## Important APIs/data structures
Defines `PA_SHSYM(...)`. Converts `+` to `x`, removes spaces, maps non-shell identifier characters to underscores, and preserves case.

## Control flow
Pure m4 substitution pipeline.

## Dependencies
Uses m4 string substitution functions.

## Integration points
Used for cache variable names in flag and header probes.

## Risks
Sanitized names can collide for distinct raw strings. Preserving case may matter in shell variables on unusual environments.

## Test/build signals
Generated configure scripts should use valid shell variable names for all tested flags and headers.
