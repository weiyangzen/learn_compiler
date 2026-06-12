# Research: sources/rust/tests/rustdoc-js/auxiliary/macro-in-module.rs

## Purpose
Rust source fixture for rustdoc search behavior in `macro-in-module.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include mod `hidden_macro_module`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data. Acts as an auxiliary crate dependency for another listed rustdoc test rather than a standalone top-level assertion file.

## Risks
Small fixture size means accidental edits can remove the only item that the assertion depends on.

## Test/Build Signals
Source is 7 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
