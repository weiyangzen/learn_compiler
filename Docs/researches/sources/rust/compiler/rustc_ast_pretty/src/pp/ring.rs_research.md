# Research: sources/rust/compiler/rustc_ast_pretty/src/pp/ring.rs

## Purpose

This file provides a small ring-buffer abstraction for the pretty printer. It stores a finite moving window over an abstract, monotonically increasing index space so the printer can refer to buffered tokens by stable logical indices while popping from the front.

## Important APIs/Data Structures

- `RingBuffer<T>` wraps `VecDeque<T>` plus an `offset` representing the abstract index of `data[0]`.
- `new`, `is_empty`, `push`, `clear`, `index_of_first`, `first`, `first_mut`, `pop_first`, `last`, and `last_mut` provide the buffer operations needed by `pp.rs`.
- `Index<usize>` and `IndexMut<usize>` allow lookup by abstract index after subtracting `offset`.

## Control Flow

The buffer starts empty with offset zero. `push` appends a value and returns its abstract index as `offset + len`. `pop_first` removes the front element and increments `offset`, preserving the mapping for all remaining abstract indices. Indexing subtracts `offset` from the requested abstract index and indexes into the underlying `VecDeque`.

## Dependencies

- `std::collections::VecDeque` supplies efficient front pop and back push operations.
- `std::ops::{Index, IndexMut}` exposes bracket indexing for abstract indices.

## Integration Points

`pp.rs` uses `RingBuffer<BufEntry>` for the token/size buffer. The scan stack stores abstract indices into this ring buffer; those indices remain meaningful as long as the referenced entries have not been popped. This abstraction keeps Oppen printer code close to its logical infinite-stream model without exposing wraparound details.

## Risks

Indexing uses `checked_sub(self.offset).unwrap()`, so callers must never index entries that have already been popped or indices before the current offset. `clear` empties data but does not reset `offset`; this is fine for current usage because future pushes continue with the current abstract index, but code assuming reset-to-zero would be wrong. The type is `pub(super)`, limiting misuse to the pretty-printer module.

## Test/Build Signals

Signals come mainly through pretty-printer behavior. Failures would appear as panics from invalid indexing, incorrect line-breaking due to stale scan-stack indices, or malformed output after extensive buffering and popping. Unit coverage for push/pop/index offset behavior would directly exercise this file.
