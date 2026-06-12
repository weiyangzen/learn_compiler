# Research: sources/nasm/autoconf/m4/pa_sym.m4

## Purpose
Creates compact C preprocessor symbols from arbitrary strings.

## Important APIs/data structures
Defines `PA_SYM(prefix, string)` by applying `PA_CSYM` and compacting repeated underscores.

## Control flow
Pure m4 expansion.

## Dependencies
Depends on `PA_CSYM`.

## Integration points
Used by flag and attribute probes to define `HAVE_*` or flag-specific preprocessor symbols.

## Risks
Compacting underscores increases collision risk between similar raw strings.

## Test/build signals
Generated `config.h` names should be stable and valid C identifiers.
