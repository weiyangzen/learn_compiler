# Research: sources/yasm/libyasm/tests/strucsize.asm

## Purpose
Tests NASM `struc` size symbols and nested `istruc` initialization.

## Important APIs/Data Structures
Defines `TST1` containing `.a resd 2`, `TST2` containing `.b resb TST1_size`, then emits nested `istruc`/`at`/`iend` blocks and final `dw TST1_size`, `dw TST2_size`.

## Control Flow
Structure definitions create size symbols, the `tst2` instance initializes a `TST2.b` field with an embedded `TST1`, and the file emits structure sizes for verification.

## Dependencies
Depends on NASM structure macro handling, reserve directives in structure definitions, and word data emission.

## Integration Points
Integrates macro/preprocessor structure support with the core symbol/value system that materializes `_size` labels.

## Risks
Risk is wrong nested structure offset or size propagation, especially when a structure size is used as another structure field length.

## Test/Build Signals
Signal is successful assembly with expected emitted words for both size symbols.
