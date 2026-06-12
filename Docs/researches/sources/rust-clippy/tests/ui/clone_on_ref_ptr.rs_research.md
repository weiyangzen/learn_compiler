# Research: sources/rust-clippy/tests/ui/clone_on_ref_ptr.rs

## Purpose

This Clippy UI fixture exercises `clone_on_ref_ptr` lint behavior. Active lint configuration in the file targets `clippy::clone_on_ref_ptr` or closely related lint interactions. The source contains 13 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn clone_on_ref_ptr`, `fn trait_object`, `fn func`, `fn issue15741`, `struct SomeImpl`, `trait SomeTrait`, `impl SomeTrait for SomeImpl`, `macro try_opt`, `mod issue2076`, `mod issue15009`.
- Crate/item attributes include `#![warn(clippy::clone_on_ref_ptr)]`, `#[allow(clippy::needless_borrow, clippy::unnecessary_mut_passed)]`, `#[allow(clippy::double_parens)]`.
- Important exercised APIs include Rust `as` casts, `Clone`/`Copy` behavior, interior mutability types.

## Control Flow

- The exercised control-flow forms include match expressions, closures, macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue15741`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 10: `//~^ clone_on_ref_ptr`; line 12: `//~^ clone_on_ref_ptr`; line 14: `//~^ clone_on_ref_ptr`; line 16: `//~^ clone_on_ref_ptr`; line 31: `//~^ clone_on_ref_ptr`; line 39: `match $expr {`.

## Dependencies

- Local/import dependencies: `use `std::rc::{Rc, Weak as RcWeak}``, `use `std::sync::{Arc, Weak as ArcWeak}``, `use `std::rc::Rc``, `use `std::rc::{Rc, Weak}``, `use `std::sync::atomic::{AtomicU32, Ordering}``.

## Integration Points

- Located in Clippy UI test tree at `clone_on_ref_ptr.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::clone_on_ref_ptr`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Raw pointer or `unsafe` examples can be invalidated by Rust type-checking or provenance rule changes independent of Clippy logic.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 13.
- Sample expected markers: line 10: `//~^ clone_on_ref_ptr`; line 12: `//~^ clone_on_ref_ptr`; line 14: `//~^ clone_on_ref_ptr`; line 16: `//~^ clone_on_ref_ptr`; line 31: `//~^ clone_on_ref_ptr`; line 49: `//~^ clone_on_ref_ptr`; plus 7 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

