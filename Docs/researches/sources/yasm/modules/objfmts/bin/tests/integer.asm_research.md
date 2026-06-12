# Research: sources/yasm/modules/objfmts/bin/tests/integer.asm

## Purpose
This fixture tests normal integer constant output for common storage sizes in flat binary mode.

## Important APIs/Data Structures
It uses `db`, `dw`, `dd`, `dq`, and `dt` with constants sized to fit their destinations.

## Control Flow
There is no runtime flow. The assembler emits each integer in source order.

## Dependencies
It depends on integer literal parsing, little-endian byte output, and support for 80-bit `dt` integer emission.

## Integration Points
`bin_test.sh` assembles it with `-f bin` and compares against `integer.hex`.

## Risks
Endianness and `dt` width handling are the main regression risks. Since values fit, warnings would indicate an output-size bug.

## Test/Build Signals
Passing output matches `integer.hex` without unexpected diagnostics.
