# Research: sources/nasm/travis/test/zerobyte.json

## Purpose
This JSON declares the accidental duplicate REX-prefix regression test.

## Important APIs/Data Structures
It defines `id` `zerobyte`, `format` `bin`, `source` `zerobyte.asm`, and target `zerobyte.bin`.

## Control Flow
The harness assembles the source and compares the flat binary output.

## Dependencies
It depends on the JSON runner and adjacent assembly fixture.

## Integration Points
It maps the REX-prefix length regression into binary-output checks.

## Risks
No stderr target is declared, so this fixture primarily detects byte and length changes.

## Test/Build Signals
Passing output is a stable `zerobyte.bin`.
