# Research: sources/rust/library/coretests/tests/iter/sources.rs

## Purpose
This file tests iterator source constructors such as `repeat`, `repeat_with`, `successors`, `once`, `once_with`, `empty`, and `repeat_n`.

## Important APIs/Data Structures
The tests use `repeat`, `repeat_with`, `repeat_n`, `successors`, `once`, `once_with`, `empty`, `take`, collection, `count`, `last`, and drop/clone tracking structs.

## Control Flow
Tests build source iterators, bound infinite ones with `take`, collect or inspect output, and verify laziness. `repeat_n` tests track drops and clone panics to ensure partially initialized repeated values are handled soundly.

## Dependencies
The file depends on `core::iter::*`, parent iterator helpers, `Cell`, panic behavior, and clone/drop semantics.

## Integration Points
It is included by `iter/mod.rs` and validates the constructors that produce base iterators before adapters are applied.

## Risks
Risks include eager generation, incorrect clone/drop accounting in `repeat_n`, unsound behavior when cloning panics, and wrong exact-length behavior for finite sources.

## Test/Build Signals
Passing tests indicate iterator sources are lazy, correctly bounded where finite, and safe around clone/drop edge cases.
