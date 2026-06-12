# Research: sources/rust-clippy/tests/ui/declare_interior_mutable_const.rs

## Purpose

This Clippy UI fixture exercises `declare_interior_mutable_const` lint behavior. Active lint configuration in the file targets `clippy::declare_interior_mutable_const` or closely related lint interactions. The source contains 28 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn make_ptr`, `fn casted_to_cell_ptr`, `struct CellStruct`, `struct NestedCell`, `struct Assoc`, `struct AssocCell`, `enum CellEnum`, `enum GenericEnumCell`, `enum GenericNestedEnumCell`, `trait ConstDefault`, `trait CellTrait`, `trait CellWithAssoc`, `trait WithAssoc`, `trait WithLayeredAssoc`, `trait WithGenericAssoc`, `trait WithGenericAssocCell`, `impl Assoc`, `impl AssocCell`, `impl ConstDefault for u32`, plus 48 more.
- Crate/item attributes include `#![deny(clippy::declare_interior_mutable_const)]`, `#![allow(clippy::missing_const_for_thread_local)]`.
- Important exercised APIs include Rust `as` casts, interior mutability types, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include macros, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 12: `const UNSAFE_CELL: UnsafeCell<u32> = UnsafeCell::new(0); //~ declare_interior_mutable_const`; line 13: `const REF_CELL: RefCell<u32> = RefCell::new(0); //~ declare_interior_mutable_const`; line 14: `const CELL: Cell<u32> = Cell::new(0); //~ declare_interior_mutable_const`; line 28: `const CELL_TUPLE: (bool, Cell<u32>) = (true, Cell::new(0)); //~ declare_interior_mutable_const`; line 29: `const CELL_ARRAY: [Cell<u32>; 2] = [Cell::new(0), Cell::new(0)]; //~ declare_interior_mutable_const`; line 37: `//~v declare_interior_mutable_const`.

## Dependencies

- Local/import dependencies: `use `core::cell::{Cell, RefCell, UnsafeCell}``, `use `core::mem::{ManuallyDrop, MaybeUninit}``, `use `core::ptr``, `use `core::sync::atomic::AtomicUsize``.

## Integration Points

- Located in Clippy UI test tree at `declare_interior_mutable_const.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::declare_interior_mutable_const`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 28.
- Sample expected markers: line 12: `const UNSAFE_CELL: UnsafeCell<u32> = UnsafeCell::new(0); //~ declare_interior_mutable_const`; line 13: `const REF_CELL: RefCell<u32> = RefCell::new(0); //~ declare_interior_mutable_const`; line 14: `const CELL: Cell<u32> = Cell::new(0); //~ declare_interior_mutable_const`; line 28: `const CELL_TUPLE: (bool, Cell<u32>) = (true, Cell::new(0)); //~ declare_interior_mutable_const`; line 29: `const CELL_ARRAY: [Cell<u32>; 2] = [Cell::new(0), Cell::new(0)]; //~ declare_interior_mutable_const`; line 37: `//~v declare_interior_mutable_const`; plus 22 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

