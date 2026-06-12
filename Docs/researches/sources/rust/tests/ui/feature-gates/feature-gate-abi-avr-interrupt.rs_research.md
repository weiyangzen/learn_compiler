# Research: sources/rust/tests/ui/feature-gates/feature-gate-abi-avr-interrupt.rs

## Purpose
This UI test verifies that the `no_core` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S; traits: T; impls: T for S, S; functions: fu, f, m, mu, dm, dmu, and 2 more; types: TA, TAU; attributes: no_core, feature(no_core, lang_items)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates minicore; imports minicore::*; core/no_core surface; foreign ABI blocks avr-interrupt, avr-non-blocking-interrupt

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-abi-avr-interrupt.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-abi-avr-interrupt.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
compile flags: --target=avr-none -C target-cpu=atmega328p --crate-type=rlib; target/test filters: //@ needs-llvm-components: avr, //@ ignore-backends: gcc; expected diagnostics are encoded inline (14 diagnostic marker(s))

Notable harness directives: //@ add-minicore; //@ needs-llvm-components: avr; //@ compile-flags: --target=avr-none -C target-cpu=atmega328p --crate-type=rlib; //@ ignore-backends: gcc

Feature attributes under test or enabled for setup: no_core, lang_items

Representative diagnostic markers: //~^ ERROR extern "avr-non-blocking-interrupt" ABI is experimental; //~^ ERROR extern "avr-interrupt" ABI is experimental
