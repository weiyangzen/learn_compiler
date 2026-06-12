# Research: sources/rust/compiler/rustc_thread_pool/tests/scope_join.rs

## Purpose
This integration test demonstrates that `scope` can emulate `join` for stack-borrowing parallel work, using an in-place quicksort over a mutable slice.

## Important APIs/Data Structures
`pseudo_join` accepts two `FnOnce() + Send` closures and runs one through `rustc_thread_pool::scope` while executing the other directly.

`quick_sort`, `partition`, and `is_sorted` are local test helpers over `T: PartialOrd + Send` or `T: Send + Ord`.

## Control Flow
`quick_sort` partitions the slice, splits it into disjoint mutable halves with `split_at_mut`, and recursively sorts the halves through `pseudo_join`. `pseudo_join` spawns one closure in a scope and runs the other before scope exit waits for spawned work.

The test creates a reversed vector, sorts it, and asserts the result is ordered.

## Dependencies
The only external dependency is `rustc_thread_pool::scope`.

## Integration Points
The test validates scoped tasks that borrow stack data and mutable slice partitions. It exercises scope lifetime guarantees that static `spawn` cannot provide.

## Risks
The test assumes `scope` waits for spawned work before returning; any regression could expose use-after-return or unsorted output. The quicksort partition is simple and deterministic, so failures are likely scope scheduling/lifetime issues rather than algorithmic nondeterminism.

## Test/Build Signals
Passing this test signals scoped spawning can safely express divide-and-conquer borrowing patterns equivalent to `join`.
