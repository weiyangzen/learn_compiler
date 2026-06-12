# Research: sources/nasm/test/xcrypt.asm

## Purpose
VIA PadLock/crypto mnemonic regression for REP-prefixed and unprefixed forms.

## Important APIs/Data Structures
Uses BITS 32 and xstore, xcryptecb, xcryptcbc, xcryptctr, xcryptcfb, xcryptofb, montmul, xsha1, xsha256 with and without REP.

## Control Flow
Straight-line list first emits REP-prefixed variants, then bare variants.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
REP prefix legality and obsolete/rare instruction table entries are the main regression surface.

## Test/Build Signals
Flat binary output xcrypt.bin should remain stable.
