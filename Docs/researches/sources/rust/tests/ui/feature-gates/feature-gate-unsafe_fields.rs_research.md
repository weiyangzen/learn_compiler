# Research: sources/rust/tests/ui/feature-gates/feature-gate-unsafe_fields.rs

## Purpose
This UI test verifies that the `unsafe_fields` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo, FooTuple; enums: Bar; unions: Baz; attributes: warn(incomplete_features), cfg_attr(with_gate, feature(unsafe_fields)), cfg(false)

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path; unsafe blocks/items appear where the language feature requires them

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-unsafe_fields.rs`; revision matrix with_gate without_gate

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
check-pass compile success is expected; compile flags: --crate-type=lib

Notable harness directives: //@ compile-flags: --crate-type=lib; //@ revisions: with_gate without_gate; //@ [with_gate] check-pass
