# Research: sources/rust/compiler/rustc_data_structures/src/work_queue.rs

## Purpose

`work_queue.rs` defines a de-duplicating FIFO queue for dense index types, useful for compiler graph and dataflow algorithms that repeatedly schedule items until fixed point.

## Important APIs/Data Structures

`WorkQueue<T: Idx>` contains a `VecDeque<T>` for FIFO order and a `DenseBitSet<T>` for membership. Public APIs are `with_none`, `insert`, and `pop`.

## Control Flow

`with_none` creates an empty queue and bitset sized for the dense index universe. `insert` first attempts to set the membership bit; only newly inserted elements are pushed to the back of the deque. `pop` removes from the front and clears the membership bit, allowing the element to be requeued later.

## Dependencies

The module depends on `std::collections::VecDeque`, `rustc_index::Idx`, and `rustc_index::bit_set::DenseBitSet`.

## Integration Points

This utility integrates with any rustc pass that has dense IDs for blocks, nodes, or work items and needs to avoid duplicate in-flight work while preserving FIFO scheduling.

## Risks

The queue assumes inserted elements are within the bitset capacity. Duplicate prevention only applies while an element is currently queued; once popped, it can be inserted again.

## Test/Build Signals

Build success checks dense-index bitset integration. Tests should cover duplicate insertion, FIFO order, reinsert-after-pop, empty pop, and out-of-range behavior if the underlying bitset panics.
