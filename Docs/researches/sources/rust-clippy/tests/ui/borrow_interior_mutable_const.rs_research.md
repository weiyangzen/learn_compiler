# Research: sources/rust-clippy/tests/ui/borrow_interior_mutable_const.rs

## Purpose

This Clippy UI fixture exercises `borrow_interior_mutable_const` lint behavior. Active lint configuration in the file targets `clippy::borrow_interior_mutable_const` or closely related lint interactions. The source contains 29 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn deref`, `fn f`, `fn index`, `fn make_foo`, `struct S`, `struct S2`, `struct Foo`, `struct Entry`, `enum E`, `trait ConstDefault`, `trait T`, `trait Trait`, `impl ConstDefault for u32`, `impl ConstDefault for Cell<T>`, `impl S`, `impl Deref for S`, `impl S<T>`, `impl T for u32`, `impl T for i32`, plus 22 more.
- Crate/item attributes include `#![deny(clippy::borrow_interior_mutable_const)]`, `#![allow( clippy::declare_interior_mutable_const, clippy::out_of_bounds_indexing, const_item_interior_mutations, cons...`.
- Important exercised APIs include string, byte, or character iterator APIs, Rust `as` casts, `Clone`/`Copy` behavior, interior mutability types.

## Control Flow

- The exercised control-flow forms include trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `f`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@aux-build:interior_mutable_const.rs`; line 36: `let _ = &C; //~ borrow_interior_mutable_const`; line 38: `let _ = C.get(); //~ borrow_interior_mutable_const`; line 43: `let _ = &C; //~ borrow_interior_mutable_const`; line 44: `let _ = &mut C; //~ borrow_interior_mutable_const`; line 48: `C.swap(&local) //~ borrow_interior_mutable_const`.

## Dependencies

- Local/import dependencies: `sources/rust-clippy/tests/ui/auxiliary/interior_mutable_const.rs`, `use `core::cell::{Cell, UnsafeCell}``, `use `core::ops::{Deref, Index}``.
- Compiletest directives affecting dependencies/build: `//@aux-build:interior_mutable_const.rs`.

## Integration Points

- Located in Clippy UI test tree at `borrow_interior_mutable_const.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::borrow_interior_mutable_const`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- Compiletest directives: `//@aux-build:interior_mutable_const.rs`.
- Expected diagnostic marker count: 29.
- Sample expected markers: line 36: `let _ = &C; //~ borrow_interior_mutable_const`; line 38: `let _ = C.get(); //~ borrow_interior_mutable_const`; line 43: `let _ = &C; //~ borrow_interior_mutable_const`; line 44: `let _ = &mut C; //~ borrow_interior_mutable_const`; line 48: `C.swap(&local) //~ borrow_interior_mutable_const`; line 53: `let _ = &C; //~ borrow_interior_mutable_const`; plus 23 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

