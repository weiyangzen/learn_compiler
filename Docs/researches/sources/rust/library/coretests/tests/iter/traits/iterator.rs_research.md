# Research: sources/rust/library/coretests/tests/iter/traits/iterator.rs

## Purpose
This large file tests the base `Iterator` trait's provided methods. It covers comparison helpers, nth and advance methods, last/min/max, size hints, all/any/find/try_find/position/count, ordering checks, partitioning, collection helpers, reduce/try_reduce, array chunking, next chunks, map while, and other trait-level operations.

## Important APIs/Data Structures
Important APIs include `zip`, `Ordering`, `ControlFlow::{Break, Continue}`, `NonZero`, `RefCell`, `Iterator` comparison methods, `advance_by`, `advance_back_by`, `is_sorted`, `is_partitioned`, `partition_in_place`, `try_collect`, `try_reduce`, and panic auto-trait compile checks.

## Control Flow
The file is assertion-heavy: small iterators are consumed through each provided method and compared to expected values. Fallible tests use `Result`, `Option`, and `ControlFlow` to verify early exits. Some helper functions intentionally panic or mutate state to test order and cleanup.

## Dependencies
It depends on core iterator APIs, unstable iterator feature gates enabled by the crate root, `std::panic` auto-trait checks, and `RefCell` for stateful predicates.

## Integration Points
It is included by `iter/traits/mod.rs` and is the broadest coverage point for default iterator method contracts.

## Risks
Because default methods are heavily reused, risks include accidental changes to evaluation order, residual iterator state, short-circuit behavior, panic propagation, and exact error values from advance methods.

## Test/Build Signals
Passing this file is a strong signal that trait-provided iterator methods preserve their documented semantics across many consumers and fallible paths.
