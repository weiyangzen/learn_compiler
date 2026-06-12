# Research: sources/rust/library/std/src/sys/pal/sgx/waitqueue/unsafe_list.rs

## Purpose
This file implements an intrusive doubly linked list whose nodes are allocated by callers. SGX waitqueues use it to avoid heap allocation while a thread is blocking.

## Important APIs and Data Structures
`UnsafeListEntry<T>` stores `next`, `prev`, and `Option<T>`. `UnsafeList<T>` stores a self-referential sentinel pointer plus optional sentinel entry. Public APIs are `UnsafeListEntry::new`, `UnsafeList::new`, `is_empty`, unsafe `push`, unsafe `pop`, and unsafe `remove`.

## Control Flow
`init` lazily creates the sentinel node and links it to itself. `push` inserts an entry before the sentinel tail and returns a reference to the entry value. `pop` removes the first non-sentinel entry, resets its links to dangling, and returns a reference to the value. `remove` unlinks a caller-provided entry from wherever it currently sits.

## Dependencies
The file depends on `crate::mem`, `NonNull`, and runtime assertions. It has a local test module under `#[cfg(test)]`.

## Integration Points
`WaitQueue` stores `UnsafeList<SpinMutex<WaitEntry>>`, with entries allocated on waiting thread stacks. The list implementation is therefore central to SGX synchronization safety.

## Risks
This is explicitly unsafe and intrusive. Entries must not move or be dropped while linked, and returned references must not outlive the containing entry. The self-referential sentinel relies on lazy initialization and careful `NonNull` manipulation.

## Test and Build Signals
`unsafe_list/tests.rs` covers initialization, push/pop, removal orders, mixed operations, and interior-mutability behavior. It does not replace careful unsafe-code review.
