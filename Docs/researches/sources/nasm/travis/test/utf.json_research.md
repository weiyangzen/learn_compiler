# Research: sources/nasm/travis/test/utf.json

## Purpose
This JSON declares positive and negative tests for NASM UTF helper handling.

## Important APIs/Data Structures
The first object has `id` `utf`, `format` `bin`, `source` `utf.asm`, and target `utf.bin`. The second object uses `ref` `utf`, adds `option` `-DERROR`, targets `utf-error.stderr`, and sets `error` to `expected`.

## Control Flow
The harness first assembles the normal fixture, then reuses the base fixture definition for an expected-error variant.

## Dependencies
It depends on JSON test inheritance through `ref`, the assembler preprocessor definition `ERROR`, and adjacent `utf.asm`.

## Integration Points
The file ties UTF conversion byte-output coverage and UTF diagnostic coverage into the same fixture identity.

## Risks
If the `ref` behavior changes, the error test may lose source or format settings. Removing `error: expected` would convert intentional diagnostics into a harness failure.

## Test/Build Signals
Passing signals are a matching `utf.bin` for normal mode and matching `utf-error.stderr` for `-DERROR`.
