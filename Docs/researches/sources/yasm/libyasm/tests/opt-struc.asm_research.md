# Research: sources/yasm/libyasm/tests/opt-struc.asm

## Purpose
Regression fixture for NASM-style absolute structures and generated structure initialization padding.

## Important APIs/Data Structures
Defines an absolute `HOSTENT` layout with `.Name`, `.Aliases`, `.AddrList`, and `HOSTENT_size`; data and BSS symbols provide static storage and two initialized records with local `..@*.strucstart` labels.

## Control Flow
The file declares offsets in `[absolute 0]`, allocates backing storage in `.bss`, then emits `.data` records by using `times offset-($-strucstart) db 0` before each `dd` field.

## Dependencies
Depends on absolute sections, local labels, structure-like symbol offsets, `resb`/`resd`, `times`, and cross-section label arithmetic.

## Integration Points
Integrates parser support for structure macros/lowered structure output with value and optimizer handling of section-relative expressions.

## Risks
Risk is incorrect treatment of absolute symbols or local labels, causing negative padding or misplaced fields.

## Test/Build Signals
Signal is successful assembly and expected data layout bytes for the two records.
