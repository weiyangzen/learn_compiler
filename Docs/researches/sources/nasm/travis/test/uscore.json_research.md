# Research: sources/nasm/travis/test/uscore.json

## Purpose
This JSON registers the `uscore.asm` numeric conversion regression test.

## Important APIs/Data Structures
It defines one test object with `description`, `id` `uscore`, `format` `bin`, `source` `uscore.asm`, and targets for `uscore.bin` and `uscore.stderr`.

## Control Flow
The test harness assembles `uscore.asm` as a flat binary and compares both emitted bytes and diagnostics.

## Dependencies
It depends on the NASM Travis JSON runner and the adjacent assembly source.

## Integration Points
This fixture connects numeric parser coverage to the automated binary-output comparison path.

## Risks
Dropping stderr from the target list would miss parser warnings; changing the format could add object-file noise unrelated to literal conversion.

## Test/Build Signals
Passing output comparison for `uscore.bin` is the main signal that integer and floating literal spellings still map to expected bytes.
