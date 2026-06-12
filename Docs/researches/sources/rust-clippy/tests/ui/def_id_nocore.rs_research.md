# Research: sources/rust-clippy/tests/ui/def_id_nocore.rs

## Purpose

This Clippy UI fixture exercises `def_id_nocore` lint behavior. Active lint configuration in the file targets `clippy::def_id_nocore` or closely related lint interactions. Compiletest mode signals present in the file include no_core. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn start`, `fn main`, `fn as_ref`, `struct A`, `trait PointeeSized`, `trait MetaSized`, `trait Sized`, `trait Copy`, `trait Freeze`, `impl A`, `const u8`, `static str`.
- Crate/item attributes include `#![feature(no_core, lang_items)]`, `#![no_core]`, `#![allow(clippy::missing_safety_doc)]`.
- Important exercised APIs include `Clone`/`Copy` behavior, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include unsafe blocks, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 6: `unsafe extern "C" {}`; line 19: `pub unsafe trait Freeze {}`; line 32: `//~^ ERROR: methods called `as_*` usually take `self` by reference or `self` by mutabl`.

## Dependencies

- The crate is compiled under `#![no_core]`, making lang items and core availability part of the test surface.
- Nightly feature gates used: `no_core`, `lang_items`.

## Integration Points

- Located in Clippy UI test tree at `def_id_nocore.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::def_id_nocore`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Raw pointer or `unsafe` examples can be invalidated by Rust type-checking or provenance rule changes independent of Clippy logic.
- `no_std`/`no_core` setup is sensitive to lang item, prelude, and target assumptions.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 32: `//~^ ERROR: methods called `as_*` usually take `self` by reference or `self` by mutabl`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

