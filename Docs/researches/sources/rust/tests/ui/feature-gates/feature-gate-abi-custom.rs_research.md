# Research: sources/rust/tests/ui/feature-gates/feature-gate-abi-custom.rs

## Purpose
This UI test verifies that the `no_core` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S; traits: Tr; impls: Tr for S, S; functions: f7, m7, dm7, im7; types: A7; attributes: no_core, feature(no_core, lang_items)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates minicore; imports minicore::*; core/no_core surface; foreign ABI blocks custom

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-abi-custom.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-abi-custom.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
target/test filters: //@ needs-asm-support; expected diagnostics are encoded inline (11 diagnostic marker(s))

Notable harness directives: //@ add-minicore; //@ needs-asm-support

Feature attributes under test or enabled for setup: no_core, lang_items

Representative diagnostic markers: //~^ ERROR "custom" ABI is experimental; //~| ERROR functions with the "custom" ABI must be unsafe; //~ ERROR "custom" ABI is experimental
