# Research: sources/nasm/travis/test/vgather.asm

## Purpose
This fixture tests VGATHER VSIB addressing forms over XMM and YMM vector indices and multiple scale/base orderings.

## Important APIs/Data Structures
It emits `vgatherdpd` and `vgatherqpd` with XMM/YMM destinations, VSIB memory operands using `xmm2` or `ymm2` as index registers, scalar base `rcx`, scales 1, 2, 4, and 8, and mask registers represented by vector operands.

## Control Flow
The file is a linear matrix of valid addressing forms: base+index, base+index*scale, index-only, index*scale-only, and index-first plus base.

## Dependencies
It depends on NASM's VSIB parser, gather instruction table entries, scale validation, vector-index register class checks, and VEX/AVX encoding.

## Integration Points
The paired JSON assembles it as an optimized flat binary and compares `vgather.bin`.

## Risks
VSIB memory syntax is easy to confuse with normal SIB addressing. Reordering base and vector index must not lose the vector-index role, and scale defaults must remain stable.

## Test/Build Signals
The main signal is a matching `vgather.bin` under `-Ox`.
