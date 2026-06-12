# Research: sources/rust/tests/rustdoc-js/assoc-type-backtrack.rs

## Purpose
Rust source fixture for rustdoc search behavior in `assoc-type-backtrack.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Cloned`, trait `MyTrait2`, trait `MyTrait`, trait `MyFuture`, trait `MyIntoFuture`, type `Output`, type `Item`, type `Fut`, fn `next`, fn `fold`, fn `into_future`, fn `into_future_2`. Implementation blocks exercise `impl MyTrait for Cloned<I> where T: 'a + Clone, I: MyTrait<Item = &'a T>,`. Feature gates expose unstable syntax needed by this fixture: `rustdoc_internals`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
unstable feature gates: rustdoc_internals.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 47 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
