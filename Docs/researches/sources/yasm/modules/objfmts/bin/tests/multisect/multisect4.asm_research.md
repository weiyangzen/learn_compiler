# Research: sources/yasm/modules/objfmts/bin/tests/multisect/multisect4.asm

## Purpose
Exercises a realistic bootloader-style split between text, data, early BSS, copy code, normal BSS, and late BSS.

## Important APIs/Data Structures
Uses `equ`, `org`, `section`, `start=`, `align=`, `follows=`, `vfollows=`, `nobits`, `times`, and `resb`.

## Control Flow
Sets text start to `9000h`, emits initial text bytes, places `.earlybss` at `0800h`, places `.bcopy32` after `.data` but virtually after `.earlybss`, places `.bss` virtually after copy code, then redeclares `.text` and `.data` with explicit layout.

## Dependencies
Depends on the bin object format independently resolving file order and virtual order.

## Integration Points
Part of the multisect harness, with map output acting as the primary evidence for the intended layout.

## Risks
The combination of `follows` and `vfollows` can create non-obvious overlaps if either dependency graph is computed incorrectly.

## Test/Build Signals
Passing requires matching `multisect4.hex` and `multisect4.map`.
