# Research: sources/nasm/test/uscore.asm

## Purpose
Numeric lexer regression for underscores in integer and floating constants and for ambiguous exponent-looking tokens.

## Important APIs/Data Structures
Uses DD with hexadecimal, decimal, MASM-style $, suffix h, underscores, and floating exponent forms.

## Control Flow
Straight-line data emission lets NASM classify each token as integer or floating literal.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Lexer changes can misclassify 1e16-like tokens or accept underscores in the wrong lexical positions.

## Test/Build Signals
Flat binary output should distinguish integer encodings from IEEE float encodings exactly.
