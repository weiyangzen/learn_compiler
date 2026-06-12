# Research: sources/rust/library/alloc/src/collections/linked_list/tests.rs

## Purpose

`linked_list/tests.rs` is the focused unit-test suite for `LinkedList`. It exercises public behavior, private link invariants, cursor editing semantics, panic safety, drop behavior, allocator plumbing, and regression cases for linked-list pointer bugs.

## Important APIs and Data Structures

- Test helpers include `generate_test`, `list_from`, and `check_links`.
- `check_links` directly inspects private `head`, `tail`, `len`, `Node::next`, and `Node::prev` to verify internal structural consistency.
- The suite imports `CrashTestDummy`, `Panic`, and `struct_with_counted_drop` to validate destructor and unwinding behavior.
- `rand::RngCore` drives the fuzz-style push/pop comparison against `Vec`.
- A custom allocator `A` in `test_allocator` records allocation and deallocation through `Cell<bool>`.

## Control Flow

The early tests validate ordinary collection behavior: empty pops, push/pop from both ends, length updates, front/back accessors, append from empty and non-empty lists, iterator size hints, cloned iterators, double-ended iteration, mutable iteration, reverse iteration, `clone_from`, equality, ordering, and formatting.

Structural tests repeatedly call `check_links` after append, split, fuzzed operations, cursor edits, and cursor push/pop operations. `check_links` starts at `head`, follows `next` links, validates each node's `prev`, checks `tail`, and compares the visited count to `len`.

Regression and edge-case tests cover `split_off` after issue 26021, splitting all possible positions, singleton splits, random push/pop sequences against a vector model, and cursor index updates after `pop_front`.

`extract_if` tests check empty lists, zero-sized elements, predicates that always fail or always pass, complex removal patterns across the list, and panic cases where either dropping a removed value or running the predicate unwinds.

Drop tests count destructor calls across normal drop, pop-before-drop, clear, and panic-in-drop scenarios. The allocator test creates a list with a custom allocator, pushes a node, removes it, and asserts that both allocation and deallocation happened.

## Dependencies

The tests depend on the parent `linked_list.rs` module through `use super::*`, which gives access to private fields and `Node`. They also depend on `std::panic`, `std::thread`, `rand::RngCore`, `crate::testing::crash_test`, `crate::testing::macros`, `crate::vec::Vec`, and `core::alloc` in the allocator test.

Some tests are conditionally skipped for Emscripten thread support, Miri runtime cost, and non-unwinding panic configurations.

## Integration Points

This file is included by `linked_list.rs` with `#[cfg(test)] mod tests;`. It validates the allocator collection implementation in the Rust `alloc` library context and relies on test helpers from the broader library test infrastructure.

The tests directly encode invariants that implementation changes must preserve: bidirectional links, ownership after split/append, cursor ghost behavior, panic-safe extraction, and allocator consistency.

## Risks

Because the tests inspect private representation, they are tightly coupled to the current linked-list node layout. Intentional internal representation changes would require coordinated test updates.

Panic-safety assertions are sensitive to exact unwinding behavior and destructor order. They are valuable for leak prevention but can fail differently under panic-abort targets, which is why some are conditionally ignored.

The fuzz test is randomized but bounded. It catches many link-state regressions, but it is not exhaustive and is reduced under Miri. Cursor operations have many edge cases around the ghost node that require continued targeted tests.

## Test and Build Signals

Passing this suite signals correct basic behavior, link integrity after structural mutations, stable iterator length accounting, safe cursor index management, expected extraction semantics, and correct destructor/allocator behavior.

Build signals include successful access to private fields via module inclusion, availability of the testing support macros and crash-test types, and correct conditional compilation under Emscripten, Miri, and panic-unwind configurations.
