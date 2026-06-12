# Research: sources/nasm/asm/strfunc.c

## Purpose
Implements string transform functions that convert UTF-8 input into UTF-16 or UTF-32, little- or big-endian, for NASM string pseudo-functions.

## Important APIs/data structures
Internal converters are `utf8_to_16le`, `utf8_to_16be`, `utf8_to_32le`, and `utf8_to_32be`. `transform_func` maps `enum strfunc` entries to converters. Public API is `string_transform`.

## Control flow
Each converter performs a UTF-8 decode pass, validates continuation bytes, overlong encodings, surrogate code points, and range constraints, then emits encoded units if an output buffer is provided. `string_transform` first computes output size, allocates `outlen + 1`, null terminates, and reruns the converter into the buffer.

## Dependencies
Depends on `nasmlib.h` and `nasm.h` for allocation, endian write macros, integer types, and `enum strfunc`.

## Integration points
Called when assembler-level string transform functions such as UTF encoders are evaluated. Output buffers integrate with expression/string handling that tracks explicit lengths.

## Risks
The enum order must match the static transform table. UTF-16BE surrogate emission order appears intentionally distinct from LE and should be regression-tested. Returned buffers may contain NUL bytes.

## Test/build signals
Tests should include ASCII, multi-byte UTF-8, supplementary-plane characters, invalid continuations, overlong encodings, surrogates, incomplete sequences, and each output endian mode.
