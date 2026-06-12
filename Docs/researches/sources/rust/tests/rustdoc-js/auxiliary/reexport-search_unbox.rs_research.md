# Research: sources/rust/tests/rustdoc-js/auxiliary/reexport-search_unbox.rs

## Purpose
Rust source fixture for rustdoc search behavior in `reexport-search_unbox.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Inside`, struct `Out`, struct `Out1`, struct `Out2`. Feature gates expose unstable syntax needed by this fixture: `rustdoc_internals`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
unstable feature gates: rustdoc_internals.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data. Acts as an auxiliary crate dependency for another listed rustdoc test rather than a standalone top-level assertion file.

## Risks
Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 20 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
