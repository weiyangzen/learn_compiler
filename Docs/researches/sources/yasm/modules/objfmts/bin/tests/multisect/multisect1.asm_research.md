# Research: sources/yasm/modules/objfmts/bin/tests/multisect/multisect1.asm

## Purpose
Models a DOS `.COM` style program with a separately relocated gate segment and BSS stack, testing `follows` with virtual start overrides.

## Important APIs/Data Structures
Uses `[BITS 32]`, `[MAP all]`, `[SEGMENT ... start= vstart=]`, `follows=`, `align=`, `resb`, labels, and ordinary x86 instructions.

## Control Flow
Emits setup code in `_TEXT`, declares `GATESEG` to follow `_TEXT` with `vstart=0`, then reserves a 16-byte-aligned `.bss` after `GATESEG` and labels `stack_ends`.

## Dependencies
Depends on x86 instruction encoding and bin section placement for mixed file and virtual addresses.

## Integration Points
Part of the multisect raw-binary regression set; the map verifies placement while the hex output verifies encoded instructions and segment bytes.

## Risks
The code references `stack_ends` from an earlier section, so incorrect cross-section symbol address computation directly changes instruction operands.

## Test/Build Signals
Expected outputs are `multisect1.hex` and `multisect1.map` with no expected assembly error.
