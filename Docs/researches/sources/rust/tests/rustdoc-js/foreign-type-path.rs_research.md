# Research: sources/rust/tests/rustdoc-js/foreign-type-path.rs

## Purpose
Rust source fixture for rustdoc search behavior in `foreign-type-path.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include type `MyForeignType`, fn `my_method`, mod `aaaaaaa`. Implementation blocks exercise `impl MyForeignType`. Feature gates expose unstable syntax needed by this fixture: `extern_types`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
unstable feature gates: extern_types.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Uses unstable syntax, so parser/feature-gate or formatting changes can break this test independently of user-visible HTML intent.

## Test/Build Signals
Source is 12 lines with 0 rustdoc directives. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
