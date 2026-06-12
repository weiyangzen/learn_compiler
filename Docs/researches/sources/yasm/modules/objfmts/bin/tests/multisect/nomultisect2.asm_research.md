# Research: sources/yasm/modules/objfmts/bin/tests/multisect/nomultisect2.asm

## Purpose
Baseline fixture for default raw-binary section ordering with `org 0x100`.

## Important APIs/Data Structures
Uses `org`, `[map all]`, `.bss`, `.data`, `.text`, `resb`, and `times`.

## Control Flow
Sets the origin to `0x100`, declares a BSS reservation, emits data bytes, then emits text bytes.

## Dependencies
Depends on origin handling, default section ordering, and map address calculation in the bin object format.

## Integration Points
Validated by `bin_multi_test.sh`, especially via map comparison.

## Risks
Origin application may be inconsistently applied to BSS versus progbits sections if layout code changes.

## Test/Build Signals
Passing requires matching `nomultisect2.hex` and `nomultisect2.map`.
