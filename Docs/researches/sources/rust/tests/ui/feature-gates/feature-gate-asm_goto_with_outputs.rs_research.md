# Research: sources/rust/tests/ui/feature-gates/feature-gate-asm_goto_with_outputs.rs

## Purpose
This UI test verifies that the `asm_goto_with_outputs` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::arch::asm; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-asm_goto_with_outputs.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-asm_goto_with_outputs.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
target/test filters: //@ only-x86_64; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ only-x86_64

Representative diagnostic markers: //~^ ERROR using both label and output operands for inline assembly is unstable
