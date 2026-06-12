# Research: sources/rust/tests/rustdoc-js/full-path-function.rs

## Purpose
Rust source fixture for rustdoc search behavior in `full-path-function.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Sac`, fn `len`, fn `bar`, fn `bar2`, fn `string`, mod `sac`, mod `b`. Implementation blocks exercise `impl Sac`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Small fixture size means accidental edits can remove the only item that the assertion depends on.

## Test/Build Signals
Source is 27 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
