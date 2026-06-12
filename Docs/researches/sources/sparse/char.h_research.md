# Research: sources/sparse/char.h

## Purpose
This header declares the character and string literal parsing functions.

## Important APIs/data structures
It declares `get_char_constant(struct token *, unsigned long long *)` and `get_string_constant(struct token *, struct expression *)`.

## Control flow
There is no logic here; callers use these declarations to parse literal tokens.

## Dependencies
It relies on forward-visible `struct token` and `struct expression` declarations from including translation units.

## Integration points
Parser code includes this header to convert tokens into constant expression payloads.

## Risks
The header has no include guard in this copy, relying on simple declarations being repeat-safe. Missing forward declarations in consumers could produce compile errors.

## Test/build signals
Successful parser build and literal validation tests confirm the contract.
