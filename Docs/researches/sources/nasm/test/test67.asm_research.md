# Research: sources/nasm/test/test67.asm

## Purpose
Address-size prefix regression across BITS 16, 32, and 64, especially a16/a32/a64 explicit prefixes, REP MOVSB, and memory operand size qualifiers.

## Important APIs/Data Structures
Uses BITS switches, MOV memory operands, a16/a32/a64 prefixes, REP MOVSB, and label foo.

## Control Flow
Sequentially assembles one group per mode, comparing implicit and explicit address-size encodings under -O0 and -Ox.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Optimizer shortening and default address-size inference can change bytes between modes.

## Test/Build Signals
Metadata expects flat binary identity for unoptimized and optimized runs.
