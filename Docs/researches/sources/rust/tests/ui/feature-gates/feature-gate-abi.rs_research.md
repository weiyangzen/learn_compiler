# Research: sources/rust/tests/ui/feature-gates/feature-gate-abi.rs

## Purpose
This UI test verifies that the `no_core` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S; traits: Tr; impls: Tr for S, S; functions: f4, m4, dm4, im4; types: A4; attributes: feature(no_core, lang_items), no_core

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates minicore; imports minicore::*; core/no_core surface; foreign ABI blocks rust-call

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-abi.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-abi.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
compile flags: --crate-type=rlib; expected diagnostics are encoded inline (7 diagnostic marker(s))

Notable harness directives: // gate-test-intrinsics; //@ add-minicore; //@ compile-flags: --crate-type=rlib

Feature attributes under test or enabled for setup: no_core, lang_items

Representative diagnostic markers: //~ ERROR extern "rust-call" ABI is experimental and subject to change
