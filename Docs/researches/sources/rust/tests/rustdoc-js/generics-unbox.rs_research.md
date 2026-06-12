# Research: sources/rust/tests/rustdoc-js/generics-unbox.rs

## Purpose
Rust source fixture for rustdoc search behavior in `generics-unbox.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Out`, struct `Out1`, struct `Out2`, struct `Out3`, struct `Out4`, struct `Inside`, struct `Theta`, struct `Sigma`, type `Epsilon`, fn `alpha`, fn `beta`, fn `gamma`, fn `delta`. Feature gates expose unstable syntax needed by this fixture: `rustdoc_internals`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
unstable feature gates: rustdoc_internals.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 56 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
