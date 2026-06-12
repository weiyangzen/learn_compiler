# Research: sources/rust/library/alloctests/tests/rc.rs

## Purpose
Covers single-threaded reference counting through `Rc`, `Weak`, and `UniqueRc`, including unsized values, equality, trusted-length collection, weak counts, raw pointer round trips, copy-on-write mutation, cyclic construction, downcast, conversions, and panic cleanup.

## Important APIs/Data Structures
Important APIs include `Rc::new`, `Rc::downgrade`, `Weak::upgrade`, `Rc::strong_count`, `Rc::weak_count`, `Rc::try_unwrap`, `Rc::into_inner`, `Rc::into_raw`, `Rc::from_raw`, `Weak::into_raw`, `Weak::from_raw`, `Rc::get_mut`, `Rc::make_mut`, `Rc::new_cyclic`, `UniqueRc`, `TrustedLen`, `Any`, `Cell`, and `RefCell`.

## Control Flow
Tests construct many `Rc` shapes, clone and drop references, check counts, convert to and from raw pointers, collect from normal and adversarial iterators, trigger clone panics, mutate unique or copy-on-write contents, create cyclic references, and verify conversions from boxes, vectors, strings, slices, trait objects, and arrays.

## Dependencies
Imports `std::any::Any`, `std::cell::{Cell, RefCell}`, `std::iter::TrustedLen`, `std::mem`, and `std::rc::{Rc, UniqueRc, Weak}`. Some tests require unwinding support.

## Integration Points
This is the broad semantic test surface for `alloc::rc`. It parallels `arc.rs` but focuses on non-atomic reference counting and unique-Rc APIs.

## Risks
Raw pointer round trips must pair exact pointer forms and preserve provenance. Count assertions are sensitive to temporary references. Panic and clone-from-slice tests require unwinding to validate cleanup.

## Test/Build Signals
Assertions cover values, counts, weak upgrade state, pointer equality, drop effects, and panic behavior. Build success also checks unsizing, pin coercion, and unique-Rc feature availability.
