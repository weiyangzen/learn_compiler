# Research: sources/rust-clippy/tests/ui/borrow_deref_ref.rs

## Purpose

This Clippy UI fixture exercises `toplevel_ref_arg` lint behavior. Active lint configuration in the file targets `clippy::toplevel_ref_arg` or closely related lint interactions. The source contains 9 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn one_help`, `fn bar`, `fn foo`, `fn just_returning`, `fn dont_lint_proc_macro`, `fn issue_13584`, `fn read`, `fn issue_14934`, `fn async_main`, `fn for_each_city`, `struct S`, `struct Struct`, `enum File`, `trait Trait`, `impl io::Read for &'_ File`, `impl Struct`, `impl Trait for &Struct`, `const _`, `const i8`, plus 9 more.
- Crate/item attributes include `#![allow(dead_code, unused_variables)]`, `#[expect(clippy::toplevel_ref_arg)]`, `#[expect(clippy::toplevel_ref_arg, clippy::needless_borrow)]`.
- Important exercised APIs include boxed values and `Box` constructors, Rust `as` casts, `Clone`/`Copy` behavior, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include match expressions, loops, closures, macros, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `bar`, `foo`, `issue_13584`, `issue_14934`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@aux-build: proc_macros.rs`; line 14: `//~^ borrow_deref_ref`; line 17: `//~^ borrow_deref_ref`; line 73: `//~^^ borrow_deref_ref`; line 95: `match self {`; line 124: `//~^ borrow_deref_ref`.

## Dependencies

- Local/import dependencies: `sources/rust-clippy/tests/ui/auxiliary/proc_macros.rs`, `extern crate `proc_macros``, `use `proc_macros::with_span``, `use `std::{fs, io}``, `use `std::pin::Pin``.
- Compiletest directives affecting dependencies/build: `//@aux-build: proc_macros.rs`.

## Integration Points

- Located in Clippy UI test tree at `borrow_deref_ref.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::toplevel_ref_arg`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@aux-build: proc_macros.rs`.
- Expected diagnostic marker count: 9.
- Sample expected markers: line 14: `//~^ borrow_deref_ref`; line 17: `//~^ borrow_deref_ref`; line 73: `//~^^ borrow_deref_ref`; line 124: `//~^ borrow_deref_ref`; line 138: `//~^ borrow_deref_ref`; line 144: `//~^ borrow_deref_ref`; plus 3 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

