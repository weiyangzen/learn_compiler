# Research: sources/rust/compiler/rustc_data_structures/src/fingerprint/tests.rs

## Purpose

`fingerprint/tests.rs` verifies that commutative fingerprint combination is independent of operand order.

## Important APIs/Data Structures

- Test function: `combine_commutative_is_order_independent`.
- It creates three fixed fingerprints from `Hash64` constants.
- It enumerates all six permutations of the three values.

## Control Flow

The test computes a baseline `a.combine_commutative(b).combine_commutative(c)` and asserts that applying `combine_commutative` over every permutation yields the same fingerprint.

## Dependencies

It depends on `Fingerprint::new`, `Fingerprint::combine_commutative`, `Hash64::new`, and `super::*`.

## Integration Points

It is compiled from `#[cfg(test)] mod tests` in `fingerprint.rs` and protects the order-independent annotation/hash use case.

## Risks

The test validates associativity/commutativity for one fixed triple, not a property-based range. It does not cover ordered `combine`, byte encoding, display, or serialization.

## Test/Build Signals

`cargo test -p rustc_data_structures combine_commutative_is_order_independent` is the direct signal.
