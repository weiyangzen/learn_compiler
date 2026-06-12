# Research: sources/rust/tests/ui/feature-gates/feature-gate-effective-target-features.rs

## Purpose
This UI test verifies that the `effective_target_features` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Bar, Bar2; traits: Foo; impls: Foo for Bar, Foo for Bar2; functions: foo, main; attributes: warn(incomplete_features), cfg_attr(feature, feature(effective_target_features))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-effective-target-features.rs`; revision matrix default feature

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
target/test filters: //@ only-x86_64; expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ revisions: default feature; //@ only-x86_64

Representative diagnostic markers: //~^ ERROR `#[target_feature(..)]` cannot be applied to safe trait method; //~^ ERROR method `foo` has an incompatible type for trait
