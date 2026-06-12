# Research: sources/rust/library/coretests/tests/cell.rs

## Purpose

Tests interior mutability types, borrow tracking, mapping/splitting refs, formatting, unsized support, replacement/swapping, and const cell APIs.

## Important APIs and Data Structures

Important APIs are `UnsafeCell`, `Cell`, `RefCell`, `Ref`, `RefMut`, borrow/borrow_mut/try_borrow methods, `map`, `map_split`, filter-map accessors, `as_ptr`, `replace`, `swap`, `into_inner`, and local `NeverDrop`.

## Control Flow

The tests exercise basic mutation, raw access, runtime borrow rule enforcement and expected panics, borrow flag updates, mapped references, unsized coercions, formatting, constant construction, and replacement/swap behavior including leaked values.

## Dependencies

Depends on `core::cell::*` and `core::mem::forget`.

## Integration Points

Part of coretests for interior mutability primitives used broadly by Rust libraries.

## Risks

Borrow-state tests are sensitive to exact guard lifetimes and `forget` behavior. Panic tests validate dynamic borrow checking and must be run under the normal test harness.

## Test and Build Signals

Test signal is passing normal tests plus expected panics for invalid borrow, swap, and replace scenarios.
