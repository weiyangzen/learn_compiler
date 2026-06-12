# Research: sources/nasm/nasmlib/readnum.c

## Purpose
Parses NASM numeric constants into signed 64-bit values, supporting NASM radix prefixes/suffixes and overflow warnings.

## Important APIs/Data Structures
Exports `readnum(const char *str, bool *error)`. Uses helpers/macros `nasm_isspace`, `nasm_isalnum`, `radix_letter`, `numvalue`, `globl.dollarhex`, and warning class `WARN_NUMBER_OVERFLOW`.

## Control Flow
Skips spaces, handles an embedded leading minus, identifies numeric span, detects prefix/suffix radix forms, accumulates digits while ignoring underscores, warns on 64-bit overflow, updates `error`, and returns signed result.

## Dependencies
Depends on `compiler.h`, `nctype.h`, `nasmlib.h`, `nasm.h`, and `error.h`.

## Integration Points
Used by scanner/preprocessor expression handling for numeric tokens and `%assign`-style values.

## Risks
Overflow warning does not stop accumulation, so wrapped values may be returned. `$` hex parsing depends on global assembler mode.

## Test/Build Signals
Tests should cover decimal, binary/octal/hex radix letters, `$` hex mode, underscores, invalid digits, negative values, and overflow warning emission.
