# Research: sources/yasm/modules/objfmts/bin/tests/float.asm

## Purpose
This fixture tests successful floating-point constant encoding in flat binary output.

## Important APIs/Data Structures
It uses `dw`, `dd`, `dq`, and `dt` to emit positive and negative floating constants at half/word-like, single, double, and extended sizes.

## Control Flow
There is no runtime flow. The assembler converts each literal into binary representation in sequence.

## Dependencies
It depends on Yasm's floating literal parser and architecture/object output routines for size-specific floating encodings.

## Integration Points
`bin_test.sh` assembles it with `-f bin` and compares bytes against `float.hex`.

## Risks
Floating output is sensitive to rounding, extended precision layout, and underflow/overflow policy. Any change in conversion library behavior can alter expected bytes.

## Test/Build Signals
Passing output matches `float.hex`.
