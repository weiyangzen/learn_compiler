# Research: sources/yasm/modules/arch/lc3b/tests/lc3b-basic.asm

## Purpose
Basic LC-3b instruction encoding fixture for arithmetic, logical, and branch instructions.

## Important APIs/Data Structures
Uses `add` and `and` with register and immediate operands, labels `label`/`label2`, and `brz`/`br` branch forms.

## Control Flow
Assembler encodes register-register operations, immediate forms, resolves a backward/near branch to `label`, and a forward branch to `label2`.

## Dependencies
Depends on LC-3b parser identifier handling, register parsing, immediate sizing, label resolution, and bytecode output.

## Integration Points
Integrates parser and `lc3bbc.c` output behavior with expected hex fixtures.

## Risks
Risk is register field ordering, immediate sign/width validation, or PC-relative branch displacement errors.

## Test/Build Signals
Signal is expected `.hex` output from the LC-3b test script.
