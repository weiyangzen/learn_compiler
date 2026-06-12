# Research: sources/rust/library/alloctests/testing/ord_chaos.rs

## Purpose
Defines deliberately unusual ordering types used to stress ordered collections and sorting algorithms. The helpers model non-transitive order, runtime-flipped order, and equality based on only part of a value.

## Important APIs/Data Structures
`Cyclic3` implements an `Ord` cycle across `A`, `B`, and `C`. `Governor` owns a `Cell<bool>` flipped by `flip`. `Governed<'a, T>` compares through a shared governor and reverses order when flipped. `IdBased` compares and hashes semantic identity by `id` while carrying an ignored `String` name.

## Control Flow
Tests construct values, insert or sort them, then rely on comparison implementations to produce adversarial behavior. `Governed` asserts both compared values share the same `Governor`, computes the underlying order, and optionally reverses it.

## Dependencies
Uses `std::cell::Cell`, `std::cmp::Ordering`, `std::ptr`, and `crate::string::String` from the included alloc implementation.

## Integration Points
These types are fixtures for collection and sorting tests that need to verify memory safety and internal invariants even when `Ord` is pathological or changes over time.

## Risks
The types intentionally violate normal ordering assumptions, so test assertions must avoid expecting sorted mathematical order. `Governed` panics if values from different governors are compared. `IdBased` ignores `name`, which can surprise generic equality checks.

## Test/Build Signals
Signals come from downstream tests completing without UB, leaks, or invariant panics. Build failures would indicate changed visibility of `crate::string::String` or trait signatures.
