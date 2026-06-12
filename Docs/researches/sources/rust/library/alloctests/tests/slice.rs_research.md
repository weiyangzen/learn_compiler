# Research: sources/rust/library/alloctests/tests/slice.rs

## Purpose
Provides extensive semantic coverage for slice and vector-like APIs: construction, indexing, first/last access, splitting, push/pop/remove/insert, searching, reversing, rotating, concatenation, iteration, chunking, copying, boxed slices, overflow panics, pattern matching, and chunk grouping.

## Important APIs/Data Structures
Uses helpers `square`, `is_odd`, macro `assert_order!`, local `Foo`, `Rc`, `fmt`, `panic`, `identity`, and many slice APIs including `get`, `first`, `split_first`, `split_last`, ranges, `swap_remove`, `retain`, `binary_search`, `reverse`, `rotate_left`, `rotate_right`, `concat`, `join`, `iter`, `iter_mut`, `split`, `splitn`, `rsplit`, `windows`, `chunks`, `chunks_exact`, `rchunks`, mutable chunk variants, `copy_from_slice`, `repeat`, subslice patterns, `chunk_by`, and `chunk_by_mut`.

## Control Flow
Each test constructs small representative arrays, slices, vectors, or boxed slices, invokes one API family, and asserts exact values, iterator output, size hints, mutation effects, or panic behavior. Later tests cover broad pattern matching and chunk grouping through many match arms and mutable transformations.

## Dependencies
Imports `std::cmp::Ordering::{Equal, Greater, Less}`, `std::convert::identity`, `std::rc::Rc`, and `std::{fmt, panic}`. It relies heavily on nightly slice features enabled by the test root.

## Integration Points
This is the main listed correctness suite for slice APIs used by `Vec`, boxed slices, and many collection internals. It complements `benches/slice.rs`, which measures similar operations.

## Risks
The file is large and easy to regress through subtle iterator or panic-message changes. Some tests intentionally trigger panics or overflow and must remain isolated. Mutable iterator tests must avoid aliasing assumptions beyond safe APIs.

## Test/Build Signals
Assertions cover exact outputs, iterator size hints, mutation results, and `should_panic` cases. Build success checks availability of many unstable slice APIs.
