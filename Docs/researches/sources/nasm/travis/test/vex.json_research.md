# Research: sources/nasm/travis/test/vex.json

## Purpose
This JSON configures valid and invalid explicit REX/VEX/EVEX prefix tests.

## Important APIs/Data Structures
The base object has `id` `vex`, `format` `bin`, `source` `vex.asm`, `option` `-Ox`, and target `vex.bin`. Two referenced objects add `-DERROR=1` and `-DERROR=2`, target separate stderr files, and mark errors expected.

## Control Flow
The harness runs the optimized success case first, then two expected-error variants that expose different failure timing.

## Dependencies
It depends on JSON test inheritance, optimizer mode, and the source's `ERROR` preprocessor checks.

## Integration Points
It is the test-runner entry point for explicit prefix decorator validation.

## Risks
Conflating the two error variants can mask pass-order differences. Removing optimization can change prefix selection and reduce coverage.

## Test/Build Signals
Passing signals are stable `vex.bin`, `vex1.stderr`, and `vex2.stderr`.
