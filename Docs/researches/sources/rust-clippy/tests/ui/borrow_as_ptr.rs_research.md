# Research: sources/rust-clippy/tests/ui/borrow_as_ptr.rs

## Purpose

This Clippy UI fixture exercises `borrow_as_ptr` lint behavior. Active lint configuration in the file targets `clippy::borrow_as_ptr` or closely related lint interactions. The source contains 7 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn a`, `fn main`, `fn issue_13882`, `fn implicit_cast`, `fn issue_15141`, `fn issue15389`, `trait pointers`, `const i32`, `const usize`, `const dyn`, `const u32`.
- Crate/item attributes include `#![warn(clippy::borrow_as_ptr)]`, `#![allow(clippy::useless_vec, clippy::ptr_offset_by_literal)]`.
- Important exercised APIs include vector collections, string, byte, or character iterator APIs, Rust `as` casts, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue_13882`, `issue_15141`, `issue15389`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@aux-build:proc_macros.rs`; line 15: `//~^ borrow_as_ptr`; line 23: `//~^ borrow_as_ptr`; line 27: `//~^ borrow_as_ptr`; line 33: `//~^ borrow_as_ptr`; line 39: `//~^ borrow_as_ptr`.

## Dependencies

- Local/import dependencies: `sources/rust-clippy/tests/ui/auxiliary/proc_macros.rs`, `extern crate `proc_macros``.
- Compiletest directives affecting dependencies/build: `//@aux-build:proc_macros.rs`.

## Integration Points

- Located in Clippy UI test tree at `borrow_as_ptr.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::borrow_as_ptr`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Raw pointer or `unsafe` examples can be invalidated by Rust type-checking or provenance rule changes independent of Clippy logic.

## Test/Build Signals

- Compiletest directives: `//@aux-build:proc_macros.rs`.
- Expected diagnostic marker count: 7.
- Sample expected markers: line 15: `//~^ borrow_as_ptr`; line 23: `//~^ borrow_as_ptr`; line 27: `//~^ borrow_as_ptr`; line 33: `//~^ borrow_as_ptr`; line 39: `//~^ borrow_as_ptr`; line 43: `//~^ borrow_as_ptr`; plus 1 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

