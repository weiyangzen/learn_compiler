# Research: sources/nasm/travis/test/vmread.json

## Purpose
This JSON defines VMREAD/VMWRITE success and expected-error tests.

## Important APIs/Data Structures
The base object has `id` `vmread`, `format` `bin`, `source` `vmread.asm`, and targets `vmread.bin` and `vmread.ok.stderr`. The referenced error object adds `-DERROR`, targets `vmread.err.stderr`, and sets `error` to `expected`.

## Control Flow
The harness assembles the legal forms, then assembles the same source with invalid forms enabled and expects failure.

## Dependencies
It depends on source-level `ERROR` gating and JSON `ref` inheritance.

## Integration Points
This file anchors VMX operand-size diagnostics in the regression suite.

## Risks
The success case includes stderr comparison, so warning text changes can affect the test even when bytes are stable.

## Test/Build Signals
Expected signals are matching binary and ok stderr for normal mode, and matching error stderr for `-DERROR`.
