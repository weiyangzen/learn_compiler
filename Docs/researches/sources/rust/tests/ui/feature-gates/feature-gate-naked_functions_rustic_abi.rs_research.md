# Research: sources/rust/tests/ui/feature-gates/feature-gate-naked_functions_rustic_abi.rs

## Purpose
This UI test verifies that the `rust_cold_cc` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: rust_implicit, rust_explicit, rust_cold, main; attributes: feature(rust_cold_cc)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::arch::naked_asm; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-naked_functions_rustic_abi.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-naked_functions_rustic_abi.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
target/test filters: //@ needs-asm-support, //@ only-x86_64; expected diagnostics are encoded inline (3 diagnostic marker(s))

Notable harness directives: //@ needs-asm-support; //@ only-x86_64

Feature attributes under test or enabled for setup: rust_cold_cc

Representative diagnostic markers: //~^ ERROR `#[naked]` is currently unstable on `extern "Rust"` functions; //~^ ERROR `#[naked]` is currently unstable on `extern "rust-cold"` functions
