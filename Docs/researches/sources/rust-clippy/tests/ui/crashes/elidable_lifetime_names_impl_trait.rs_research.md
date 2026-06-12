# Research: sources/rust-clippy/tests/ui/crashes/elidable_lifetime_names_impl_trait.rs

## Purpose

This Clippy UI fixture exercises crash regression coverage for `elidable_lifetime_names_impl_trait`. Active lint configuration in the file targets `clippy::elidable_lifetime_names` or closely related lint interactions. The source contains 2 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn baz`, `fn main`, `struct Bar`, `struct Baz`, `trait Foo`, `impl Foo for Baz<'a>`, `impl Bar`, `impl Foo + 'a`.
- Crate/item attributes include `#![deny(clippy::elidable_lifetime_names)]`, `#![allow(dead_code)]`.

## Control Flow

- The exercised control-flow forms include trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 13: `//~^ elidable_lifetime_names`; line 17: `//~^ elidable_lifetime_names`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `crashes/elidable_lifetime_names_impl_trait.rs`, so compiletest treats it as an individual UI fixture.
- Part of the crash-regression suite; its main integration contract is that Clippy must analyze it without panicking or producing unstable diagnostics.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 2.
- Sample expected markers: line 13: `//~^ elidable_lifetime_names`; line 17: `//~^ elidable_lifetime_names`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

