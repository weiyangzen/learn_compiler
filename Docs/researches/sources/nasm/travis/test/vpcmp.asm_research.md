# Research: sources/nasm/travis/test/vpcmp.asm

## Purpose
This fixture verifies AVX-512 VPCMP and legacy-named vector compare forms that write mask registers.

## Important APIs/Data Structures
It emits `vpcmpeqb/w/d/q`, `vpcmpgtb/w/d/q`, immediate `vpcmpb/w/d/q`, and alias predicates such as `vpcmpneq*` and `vpcmple*`. Operands use `k2{k2}` writemask/merge syntax with ZMM sources.

## Control Flow
Assembly is a linear list grouped by equality/greater-than aliases, immediate predicate forms, and non-equal/less-or-equal aliases.

## Dependencies
It depends on AVX-512 mask-register parsing, decorator handling, EVEX compare encodings, immediate predicate validation, and alias mapping.

## Integration Points
The paired JSON assembles it to a flat binary with `-Ox`, expecting `vpcmp.bin`.

## Risks
Predicate aliases must map to the correct immediate values. Mask destination plus mask merge syntax can regress independently from instruction opcode selection.

## Test/Build Signals
Stable `vpcmp.bin` output is the primary signal.
