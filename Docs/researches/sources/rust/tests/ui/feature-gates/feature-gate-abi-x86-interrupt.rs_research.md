# Research: sources/rust/tests/ui/feature-gates/feature-gate-abi-x86-interrupt.rs

## Purpose
This UI test verifies that the `no_core` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S; traits: Tr; impls: Tr for S, S; functions: f7, m7, dm7, im7; types: A7; attributes: no_core, feature(no_core, lang_items)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates minicore; imports minicore::*; core/no_core surface; foreign ABI blocks x86-interrupt

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-abi-x86-interrupt.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-abi-x86-interrupt.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
compile flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib; target/test filters: //@ needs-llvm-components: x86; expected diagnostics are encoded inline (7 diagnostic marker(s))

Notable harness directives: //@ add-minicore; //@ needs-llvm-components: x86; //@ compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib

Feature attributes under test or enabled for setup: no_core, lang_items

Representative diagnostic markers: //~ ERROR "x86-interrupt" ABI is experimental
