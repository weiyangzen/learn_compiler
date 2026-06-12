# Research: sources/yasm/modules/objfmts/bin/tests/float-err.asm

## Purpose
This fixture tests diagnostics for illegal or out-of-range floating-point constants in raw binary output.

## Important APIs/Data Structures
It emits floating constants through `db`, `dw`, `dd`, `dq`, and `dt`, including values with excessive exponent magnitude, unsupported byte-sized floats, and negative variants.

## Control Flow
There is no runtime control flow. Assembly attempts to convert each constant into the requested output size.

## Dependencies
It depends on Yasm's floating literal parser, size-specific floating conversion, diagnostic emission, and the bin test harness's expected warning/error comparison.

## Integration Points
`bin_test.sh` pairs this fixture with `float-err.errwarn`; it intentionally validates diagnostics more than output bytes.

## Risks
Floating conversion behavior can vary if parser precision or range checks change. Some lines may produce warnings versus errors depending on conversion policy, so expected diagnostics are part of the contract.

## Test/Build Signals
The pass signal is matching diagnostics in `float-err.errwarn`.
