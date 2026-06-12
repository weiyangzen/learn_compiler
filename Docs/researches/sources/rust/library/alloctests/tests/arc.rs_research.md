# Research: sources/rust/library/alloctests/tests/arc.rs

## Purpose
Covers `Arc`, `Weak`, and `UniqueArc` behavior for unsized values, equality, trusted-length collection, weak dangling, panic safety, mutable uniqueness, and pin coercions.

## Important APIs/Data Structures
Important APIs include `Arc::new`, `Arc<[T]>`, trait-object arcs, `Arc::from_iter`, `Weak`, `Arc::make_mut`, `UniqueArc`, `TrustedLen`, `Cell`, `RefCell`, and a nested `pin_coerce_unsized` module. Helper `assert_trusted_len` checks iterator traits.

## Control Flow
Tests construct arcs in different shapes, compare values and pointers, collect from normal and adversarial trusted-length iterators, intentionally panic during collection, drop weak references, mutate through copy-on-write paths, and verify unsizing/pinning conversions compile and behave.

## Dependencies
Uses `std::any::Any`, `std::cell::{Cell, RefCell}`, `std::iter::TrustedLen`, and `std::sync::{Arc, UniqueArc, Weak}`. Some tests require unwinding support.

## Integration Points
Exercises allocation-backed reference counting in the standard library's sync path. It parallels `rc.rs` for single-threaded reference counting while adding atomic/shared-thread semantics.

## Risks
Trusted-length panic tests depend on unsafe iterator contracts and unwinding. Reference count assertions are sensitive to temporary clones. Unsized and pin coercion tests rely on nightly coercion behavior.

## Test/Build Signals
Pass/fail signals cover equality semantics, no leaks during panic, correct weak upgrade/drop behavior, and successful compile-time coercions. Tests with `cfg_attr(not(panic = "unwind"), ignore)` are skipped without unwinding.
