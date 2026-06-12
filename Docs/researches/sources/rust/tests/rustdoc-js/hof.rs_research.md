# Research: sources/rust/tests/rustdoc-js/hof.rs

## Purpose
Rust source fixture for rustdoc search behavior in `hof.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `First`, struct `Second`, struct `Third`, fn `fn_ptr`, fn `fn_once`, fn `fn_mut`, fn `fn_`, fn `multiple`. Feature gates expose unstable syntax needed by this fixture: `never_type`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
unstable feature gates: never_type.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 12 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
