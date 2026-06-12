# Research: sources/rust/library/alloc/src/collections/linked_list.rs

## Purpose

`linked_list.rs` implements `alloc::collections::LinkedList`, a doubly linked, node-owning collection with O(1) front/back push and pop operations. It also defines its immutable, mutable, owning, cursor, cursor-mutating, and `extract_if` iterators plus trait integrations for allocation, iteration, comparison, hashing, cloning, formatting, extension, and auto traits.

## Important APIs and Data Structures

- `LinkedList<T, A = Global>` stores `head`, `tail`, `len`, allocator `alloc`, and a `PhantomData<Box<Node<T>, A>>` ownership marker.
- `Node<T>` contains `next`, `prev`, and `element`, with node allocation/deallocation done through `Box<Node<T>, A>` and `NonNull<Node<T>>`.
- Public stable APIs include `new`, `append`, `iter`, `iter_mut`, `is_empty`, `len`, `clear`, `contains`, `front`, `front_mut`, `back`, `back_mut`, `push_front`, `push_back`, `pop_front`, `pop_back`, `split_off`, `extract_if`, and trait-based `into_iter`.
- Allocator API support is exposed through `new_in` and generic allocator parameters on list and owning/cursor iterator types.
- Unstable APIs include `push_front_mut`, `push_back_mut`, `remove`, `retain`, and the linked-list cursor family.
- Private pointer primitives include `push_front_node`, `pop_front_node`, `push_back_node`, `pop_back_node`, `unlink_node`, `splice_nodes`, `detach_all_nodes`, `split_off_before_node`, and `split_off_after_node`.
- Iterator types are `Iter`, `IterMut`, `IntoIter`, `Cursor`, `CursorMut`, and `ExtractIf`.

## Control Flow

Node insertion allocates a boxed `Node`, converts it into `NonNull`, patches neighboring `next`/`prev` pointers, updates head or tail for edge cases, and increments `len`. Removal reverses that process by taking the appropriate head/tail/current node, relinking neighbors, decrementing `len`, reconstructing a `Box` in the original allocator, and returning the element.

`append` is O(1): an empty destination swaps with the source, while a non-empty destination links its tail to `other.head`, adopts `other.tail`, adds lengths, and clears `other`. `split_off` chooses traversal from the closer end, finds the split boundary through `IterMut` internals, then detaches the node chain by updating one boundary link and cloning the allocator for the returned list.

`Iter` and `IterMut` carry front and back node pointers plus a remaining length. `next` advances from `head`, `next_back` retreats from `tail`, and the remaining length prevents front/back crossings. `IntoIter` owns a list and repeatedly delegates to `pop_front` or `pop_back`.

`Cursor` and `CursorMut` model a circular position with a ghost non-element represented by `current == None`. Movement wraps through head/tail, `index()` returns `None` at the ghost, and `CursorMut` editing operations splice, split, insert, or remove while keeping the cursor's logical index coherent.

`ExtractIf` walks node pointers in original order. For each node, it advances its saved iterator pointer before running or acting on the predicate. Matching nodes are unlinked and yielded by value; nonmatching or unvisited nodes remain in the source list.

`Drop` repeatedly pops front nodes. A nested guard continues popping if an element destructor panics, reducing leak risk during unwinding.

## Dependencies

This file depends on `core` comparison, hashing, formatting, iterator, marker, pointer, and memory utilities; `crate::alloc::{Allocator, Global}`; `crate::boxed::Box`; and the parent module's hidden `SpecExtend` specialization trait. It conditionally includes `linked_list/tests.rs` under `#[cfg(test)]`.

The implementation relies on allocator-aware `Box` constructors, raw `NonNull` pointer manipulation, `PhantomData` for ownership and variance, and unstable Rust library features such as allocator API, cursor APIs, retain/remove, push-mut APIs, specialization, and panic-drop attributes.

## Integration Points

`collections/mod.rs` publicly re-exports `LinkedList` when global OOM handling is enabled. `FromIterator`, `Extend`, and `IntoIterator` make the list participate in standard collection pipelines. The `SpecExtend<LinkedList<T>>` specialization routes `extend(other_list)` through O(1) `append`.

The cursor APIs provide editing hooks used by `remove` and `retain`. The implementation's trait impls connect to formatting (`Debug`), equality/order comparisons, hashing, cloning, array conversion, exact/fused iterators, and `Send`/`Sync` auto-trait behavior.

## Risks

Most correctness risk is in unsafe pointer relinking. Head, tail, and length must stay synchronized for empty, singleton, split, append, and cursor-editing cases. A stale `prev` or `next` pointer can produce double drops, leaks, or traversal into a detached list.

The unsafe helpers intentionally avoid creating whole-node mutable references when element references may exist. Changes that introduce broader `&mut Node<T>` aliases could violate aliasing assumptions around `front_mut`, iterators, and cursor APIs.

Panic paths matter. `Drop` and `ExtractIf` must leave remaining nodes owned and reachable if an element destructor or predicate panics. Allocator handling must reconstruct boxes using the same allocator reference that allocated each node.

Cursor ghost/index semantics are subtle: insertion, split, push, and pop operations must preserve whether `current` points at a node or the ghost and keep `index` meaningful.

## Test and Build Signals

The paired test file covers basic push/pop/accessors, append link integrity, iterators, mutable/double-ended iteration, cloning, `Send`, equality/order including NaN partial ordering, `split_off`, fuzzed push/pop sequences, `Debug`, `extract_if`, cursor movement/editing/splitting, extension, contains, drop counting, panic during drop, and allocator deallocation.

Build signals include successful compilation with default `Global` allocation, allocator API configurations, unstable cursor/remove/retain/push-mut APIs when enabled, and doctest examples for stable and feature-gated methods. Runtime signals should include preserved `check_links` invariants, correct `len`, no leaks across panic tests, and correct allocation/deallocation pairing for `new_in`.
