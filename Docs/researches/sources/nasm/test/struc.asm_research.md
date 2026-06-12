# Research: sources/nasm/test/struc.asm

## Purpose
Structure macro regression for struc/endstruc, istruc/iend, at fields, local field labels, and nonzero structure base offsets.

## Important APIs/Data Structures
Uses struc, field labels .long/.word/.byte/.str, resd/resw/resb, istruc, at, iend, and references like teststruc1.word.

## Control Flow
Defines one normal structure and one structure with base offset -40, emits equivalent field references and initializers.

## Dependencies
Depends on NASM standard structure macro handling.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Field-offset arithmetic and local-label scoping are easy to regress when changing preprocessor symbol rules.

## Test/Build Signals
Flat binary output should remain stable for the test metadata.
