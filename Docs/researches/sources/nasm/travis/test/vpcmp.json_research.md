# Research: sources/nasm/travis/test/vpcmp.json

## Purpose
This JSON declares the VPCMP AVX-512 comparison encoding test.

## Important APIs/Data Structures
It contains one object with `id` `vpcmp`, `format` `bin`, `source` `vpcmp.asm`, `option` `-Ox`, and target `vpcmp.bin`.

## Control Flow
The test harness assembles the fixture once and compares the binary output.

## Dependencies
It depends on the JSON test runner and the assembly fixture.

## Integration Points
It ties mask-register compare encoding coverage into the binary regression suite.

## Risks
Option changes can affect encoding canonicalization, especially for aliases and optimized forms.

## Test/Build Signals
The expected signal is a byte-for-byte match for `vpcmp.bin`.
