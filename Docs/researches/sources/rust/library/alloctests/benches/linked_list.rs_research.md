# Research: sources/rust/library/alloctests/benches/linked_list.rs

## Purpose

`linked_list.rs` contains benchmarks for `std::collections::LinkedList`. It measures collection from iterators, front/back push and pop pairs, and forward/reverse iteration over immutable and mutable iterators.

## Important APIs/Data Structures

- Benchmarks use `LinkedList` and `test::Bencher`.
- `bench_collect_into` collects a 64-item slice into a linked list.
- Mutation benches cover `push_front`, `push_back`, `push_back` plus `pop_back`, and `push_front` plus `pop_front`.
- Iteration benches count 128 elements through `iter`, `iter_mut`, reversed `iter`, and reversed `iter_mut`.

## Control Flow

Each `#[bench]` prepares a small fixed list or mutable list and calls `b.iter` around the measured operation. Iteration benches assert that the counted length remains 128 so the loop cannot be reduced to no observable behavior.

## Dependencies

The file depends on `std::collections::LinkedList` and the unstable `test` benchmark harness.

## Integration Points

`benches/lib.rs` includes this module in the `allocbenches` target. It provides performance coverage for the allocation-heavy linked-list collection.

## Risks

Some mutation benches grow the same list across iterations (`push_front` and `push_back` without clearing), so they measure steady allocation and list growth rather than fixed-size mutation. The push/pop pair benches isolate repeated node allocation/deallocation more directly.

## Test/Build Signals

Signals include nightly benchmark compilation and successful iteration assertions. Performance signals are benchmark timings for collect, push, push/pop, and iterator traversal operations.
