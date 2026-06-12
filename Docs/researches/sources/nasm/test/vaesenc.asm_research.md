# Research: sources/nasm/test/vaesenc.asm

## Purpose
AES/VAES/PCLMUL encoding regression across BITS 64, 32, and 16 for legacy and AVX-512-style forms.

## Important APIs/Data Structures
Uses aesenc, vaesenc, vaesenclast, vpclmullqlqdq, vpclmulqdq, XMM/ZMM registers, and immediate 0.

## Control Flow
Repeats the same instruction group after each BITS switch to validate mode-independent instruction acceptance and prefix emission.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Vector instructions in 16-bit mode can expose prefix/address-size assumptions in encoder tables.

## Test/Build Signals
Stable assembly and diagnostics across all three mode sections.
