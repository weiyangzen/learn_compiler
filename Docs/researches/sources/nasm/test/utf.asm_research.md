# Research: sources/nasm/test/utf.asm

## Purpose
UTF conversion macro regression for string literals and error handling across UTF-16/UTF-32, little-endian, and big-endian helpers.

## Important APIs/Data Structures
Defines u/w/ul/wl/ub/wb wrappers around __utf16__, __utf32__, __utf16le__, __utf32le__, __utf16be__, and __utf32be__. Uses escaped UTF literals, DB/DW/DD, MOV immediates, and ERROR-gated invalid calls.

## Control Flow
Normal mode emits converted strings and immediate values in three endian groups; ERROR mode appends malformed conversion calls that should diagnose.

## Dependencies
Depends on NASM string literal escape parsing, UTF conversion built-ins, and preprocessor function argument validation.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Surrogate handling, endian ordering, invalid byte rejection, and diagnostic stability are the main risks.

## Test/Build Signals
Metadata has a normal binary test and an ERROR-defined test; expected signals are stable output or expected diagnostics.
