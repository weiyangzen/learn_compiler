# Research: sources/rust/tests/rustdoc-js/alias-rank-lower-140968.rs

## Purpose
Rust source fixture for rustdoc search behavior in `alias-rank-lower-140968.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Foo`, struct `Bar`. The crate is named `alias_rank_lower` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Small fixture size means accidental edits can remove the only item that the assertion depends on.

## Test/Build Signals
Source is 6 lines with 0 rustdoc directives. Expected output paths are rooted at crate `alias_rank_lower` where directives name generated pages. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
