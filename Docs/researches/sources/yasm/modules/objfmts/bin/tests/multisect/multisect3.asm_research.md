# Research: sources/yasm/modules/objfmts/bin/tests/multisect/multisect3.asm

## Purpose
Minimal test for a `nobits` custom section that follows a progbits text section, plus default BSS behavior.

## Important APIs/Data Structures
Uses `[map all]`, `section .text`, `section .foo nobits follows=.text`, `section .bss`, `resb`, and `mov ax, bx`.

## Control Flow
Emits one instruction in `.text`, reserves four bytes in `.foo`, then reserves four bytes in `.bss`.

## Dependencies
Depends on section type metadata, `follows` ordering, and reservation-length accounting in the map.

## Integration Points
Run by the multisect harness as a successful fixture.

## Risks
`nobits` sections should affect layout/map lengths without contributing initialized bytes. A regression may only be visible in output size or map positions.

## Test/Build Signals
Passing means object hex and map match the expected sidecars.
