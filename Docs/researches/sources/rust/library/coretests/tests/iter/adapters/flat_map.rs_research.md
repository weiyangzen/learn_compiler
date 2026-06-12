# Research: sources/rust/library/coretests/tests/iter/adapters/flat_map.rs

## Purpose
This file tests `Iterator::flat_map`, where each outer item maps to an inner iterator and all inner iterators are flattened.

## Important APIs/Data Structures
The tests use `flat_map`, `fold`, `try_fold`, `rfold`, `try_rfold`, and `DoubleEndedIterator` behavior when both outer and inner iterators support it.

## Control Flow
Input sequences are mapped to small inner ranges or collections, consumed normally and through fold paths, and compared to expected flattened output. Double-ended tests consume from the back to validate reverse flattening.

## Dependencies
The file depends on `core::iter::*` and iterator try-fold features.

## Integration Points
It is included by `iter/adapters/mod.rs` and overlaps conceptually with `flatten.rs`, while specifically testing the mapping stage.

## Risks
Risks include losing inner iterator state, incorrect transition between inner iterators, wrong reverse ordering, and failure to stop at the right point on try-fold breaks.

## Test/Build Signals
Passing tests indicate `flat_map` composes mapping and flattening correctly across direct and specialized consumption.
