# Research: sources/yasm/libyasm/tests/reserve-err2.asm

## Purpose
Negative reserve-count test mirroring `reserve-err1.asm` but with `rest a` commented out to isolate the other reserve diagnostics.

## Important APIs/Data Structures
Uses `resb`, `resw`, `resd`, and `resq` with negative, floating-point, and oversized expressions in normal and BSS sections.

## Control Flow
Assembler encounters invalid reserve directives before and after switching to `.bss`; without `rest`, the test focuses on the common reserve family.

## Dependencies
Depends on reserve directive validation, expression classification, and error/warning plumbing.

## Integration Points
Integrates as a narrower diagnostic fixture for storage reservation without the text-reserve variant.

## Risks
Risk is that a fix for `rest` masks or changes diagnostics for the standard `res*` directives.

## Test/Build Signals
Expected signal is controlled failure with known diagnostics.
