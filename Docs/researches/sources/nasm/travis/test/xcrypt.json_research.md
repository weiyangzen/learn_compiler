# Research: sources/nasm/travis/test/xcrypt.json

## Purpose
This JSON registers the XCRYPT instruction encoding fixture.

## Important APIs/Data Structures
It defines one object with `id` `xcrypt`, `format` `bin`, `source` `xcrypt.asm`, and target `xcrypt.bin`.

## Control Flow
The test runner assembles the source and compares the flat binary output.

## Dependencies
It depends on the Travis test harness and the adjacent assembly source.

## Integration Points
It connects obscure PadLock instruction coverage to the automated regression suite.

## Risks
No explicit optimizer option is set, so output should remain stable under the harness default.

## Test/Build Signals
Passing output is a byte-for-byte match for `xcrypt.bin`.
