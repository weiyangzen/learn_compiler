# Research: sources/nasm/travis/test/xchg.json

## Purpose
This JSON declares optimized and unoptimized checks for the `xchg` instruction matrix.

## Important APIs/Data Structures
The base object has `id` `xchg`, `format` `bin`, `source` `xchg.asm`, `option` `-Ox`, and target `xchg.bin`. The second object references it with `option` `-O0` and `update` `false`.

## Control Flow
The harness assembles the optimized case as the primary artifact, then runs an unoptimized variant without updating expected outputs.

## Dependencies
It depends on JSON `ref` inheritance and optimization option handling.

## Integration Points
It lets one source validate both optimized and unoptimized `xchg` encoding behavior.

## Risks
The `-O0` case has no explicit target in this object, so its semantics depend on the harness's inherited-target behavior and `update: false`.

## Test/Build Signals
Passing `xchg.bin` comparison and successful `-O0` run are the expected signals.
