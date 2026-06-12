# Research: sources/nasm/travis/test/xcrypt.asm

## Purpose
This fixture tests VIA PadLock/XCRYPT-family instruction encodings with and without an explicit `rep` prefix.

## Important APIs/Data Structures
It uses `bits 32` and emits `xstore`, `xcryptecb`, `xcryptcbc`, `xcryptctr`, `xcryptcfb`, `xcryptofb`, `montmul`, `xsha1`, and `xsha256`, first with `rep` and then bare.

## Control Flow
The assembly is linear: one block for prefixed forms followed by one block for unprefixed forms.

## Dependencies
It depends on NASM's xcrypt instruction table entries, REP prefix rules, 32-bit mode encoding, and flat-binary output.

## Integration Points
The paired JSON assembles this as `bin`, producing `xcrypt.bin`.

## Risks
These are obscure instructions, so table cleanups can accidentally drop aliases or prefix permissions. Prefix canonicalization must distinguish explicit `rep` from bare forms where bytes differ.

## Test/Build Signals
The expected signal is a stable `xcrypt.bin`.
