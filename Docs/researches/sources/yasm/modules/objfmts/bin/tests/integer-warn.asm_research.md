# Research: sources/yasm/modules/objfmts/bin/tests/integer-warn.asm

## Purpose
This fixture tests warnings produced when integer constants are too large for the requested output size.

## Important APIs/Data Structures
It emits oversized constants through `db`, `dw`, `dd`, `dq`, and `dt`, progressively exceeding 8-, 16-, 32-, 64-, and 80-bit storage.

## Control Flow
There is no runtime flow. Assembly evaluates each constant and truncates or diagnoses it during output.

## Dependencies
It depends on integer constant parsing, size checks during output, warning propagation, and raw binary byte emission.

## Integration Points
`bin_test.sh` compares emitted bytes to `integer-warn.hex` and diagnostics to `integer-warn.errwarn`.

## Risks
Changing truncation policy or warning wording can break expected diagnostics. The `dt` case stresses wide integer handling.

## Test/Build Signals
The test passes when both expected bytes and expected warnings match.
