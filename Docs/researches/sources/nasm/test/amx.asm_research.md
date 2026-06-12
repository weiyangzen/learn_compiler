# Research: sources/nasm/test/amx.asm

## Purpose
`amx.asm` is a 64-bit instruction-encoding fixture for Intel AMX, AMX-related AVX-512 row conversion forms, and removed/obsolete AMX-TRANSPOSE mnemonics.

## Important APIs/Data Structures
The fixture defines macro `amx 3`, constructs tile and vector register names with `%define` and token pasting, emits many AMX instructions, toggles `[warning -obsolete-removed]` and `[warning *obsolete-removed]`, and repeats the macro eight times with `%rep` and rotating register indices.

## Control Flow
The assembled code is linear instruction coverage. Preprocessor control flow expands the macro eight times, rotating tile operands to cover register combinations.

## Dependencies
It depends on NASM's instruction tables for AMX-TILE, AMX-BF16, AMX-INT8, AMX-FP16, AMX-COMPLEX, AMX-TF32, AMX-FP8, AMX-AVX512, AMX-MOVRS, and obsolete AMX-TRANSPOSE encodings. It also depends on warning-class controls and 64-bit addressing syntax.

## Integration Points
The file is part of the regression suite and validates instruction encoding, warning behavior, and parser acceptance for a broad AMX surface.

## Risks
AMX instruction specifications change, and the file explicitly documents removed AMX-TRANSPOSE instructions from a September 2025 Intel reference. Updating instruction tables can legitimately require golden output and warning expectation updates.

## Test/Build Signals
Passing signals are successful assembly in 64-bit mode, expected bytes for current AMX forms, and expected warning behavior for obsolete/removed mnemonics.
