# Research: sources/nasm/travis/test/vgather.json

## Purpose
This JSON declares the VGATHER instruction encoding test.

## Important APIs/Data Structures
It defines one object with `id` `vgather`, `format` `bin`, `source` `vgather.asm`, `option` `-Ox`, and target `vgather.bin`.

## Control Flow
The test runner assembles the fixture once and compares the generated binary.

## Dependencies
It depends on the Travis JSON harness and the adjacent assembly matrix.

## Integration Points
It connects VSIB/gather addressing coverage to automated binary regression checks.

## Risks
If the target only checks successful assembly and not bytes, subtle scale or prefix changes could slip through; this fixture includes binary output to avoid that.

## Test/Build Signals
The expected build signal is a stable `vgather.bin` artifact.
