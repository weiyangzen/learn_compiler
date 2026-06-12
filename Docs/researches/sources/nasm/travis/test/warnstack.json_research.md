# Research: sources/nasm/travis/test/warnstack.json

## Purpose
This JSON registers the warning stack regression fixture.

## Important APIs/Data Structures
It defines `id` `warnstack`, `format` `bin`, `source` `warnstack.asm`, `option` `-Ox -w+unknown-warning`, and targets `warnstack.bin` plus `warnstack.stderr`.

## Control Flow
The harness assembles the source with warning options and compares emitted diagnostics and binary output.

## Dependencies
It depends on NASM warning option parsing and the Travis JSON harness.

## Integration Points
It connects warning-stack directive behavior to the standard fixture runner.

## Risks
Warning option changes could alter stderr ordering or category text. Without stderr comparison, this test would not exercise its main behavior.

## Test/Build Signals
Passing output is stable `warnstack.stderr` and a generated `warnstack.bin`.
