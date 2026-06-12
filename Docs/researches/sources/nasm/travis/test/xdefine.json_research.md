# Research: sources/nasm/travis/test/xdefine.json

## Purpose
This JSON declares the weird macro definition regression test.

## Important APIs/Data Structures
It includes `id` `xdefine`, `format` `bin`, `source` `xdefine.asm`, `option` `-Ox`, and target `xdefine.bin`.

## Control Flow
The harness assembles the source once with optimization and compares the flat binary.

## Dependencies
It depends on the JSON runner and NASM's preprocessor/assembler pipeline.

## Integration Points
It bridges macro-expansion semantics into binary-output regression testing.

## Risks
Without a stderr target, this fixture focuses on output bytes and would not catch added warnings unless the harness treats them globally.

## Test/Build Signals
Passing output is a matching `xdefine.bin`.
