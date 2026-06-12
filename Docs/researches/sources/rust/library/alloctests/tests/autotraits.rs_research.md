# Research: sources/rust/library/alloctests/tests/autotraits.rs

## Purpose
Verifies auto-trait propagation for allocation-backed collections when element, key, value, allocator, range, and iterator types have or lack `Send` and `Sync`.

## Important APIs/Data Structures
Uses helper functions `require_sync<T: Sync>` and `require_send_sync<T: Send + Sync>`, local marker `NotSend(*const ())`, and collection types including `BTreeMap`, `BTreeSet`, `BinaryHeap`, `LinkedList`, and `VecDeque` plus ranges and iterators.

## Control Flow
Each test creates empty or representative collections/iterators and passes them to trait-bound helper functions. Successful compilation proves the type implements the expected auto traits for the given parameterization.

## Dependencies
Imports `std::ops::Range` and relies on standard collection APIs from the prelude/root imports. The tests are primarily compile-time trait checks with minimal runtime behavior.

## Integration Points
Protects public auto-trait contracts of alloc collections. It catches regressions where internal fields accidentally make a collection or iterator less sendable or synchronizable.

## Risks
These tests only assert positive trait bounds; negative cases are represented indirectly through parameter selection. Internal implementation changes can alter auto-trait derivation even when runtime behavior is unchanged.

## Test/Build Signals
Build success is the main signal. Runtime execution is trivial, but compilation fails immediately if a collection or iterator stops satisfying the required `Send`/`Sync` bound.
