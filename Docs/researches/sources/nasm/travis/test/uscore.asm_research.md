# Research: sources/nasm/travis/test/uscore.asm

## Purpose
This small binary fixture verifies NASM numeric literal parsing when underscores appear in integer and floating-point-looking tokens.

## Important APIs/Data Structures
The file uses `dd` declarations only. It covers hex literals with embedded underscores, decimal literals with separators, hex-like suffix and prefix forms, and exponent forms such as `1e16`, `1e+16`, `1e+1_6`, and `1_0e16`.

## Control Flow
Assembly is linear data emission. The first group emits integer values that should match despite underscore spelling, and the second group emits floating-point constants where `e` is treated as an exponent.

## Dependencies
It depends on NASM's tokenizer, numeric parser, underscore separator handling, and `dd` constant conversion.

## Integration Points
The paired JSON runs it as a flat binary and compares `uscore.bin` plus stderr. It interacts with expression parsing rather than instruction encoding.

## Risks
Ambiguity around `e` in hex-looking tokens is the core risk: `0x1e16`, `1e16h`, `$1e16`, and `$1e+16` must not be parsed as floats, while bare `1e16` must be. Separator handling in exponent digits can also regress.

## Test/Build Signals
The fixture should assemble to the expected binary with clean or expected stderr. Byte differences indicate numeric parsing or floating conversion changes.
