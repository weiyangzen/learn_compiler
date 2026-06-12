# Research: sources/rust-clippy/tests/ui/inline_trait_bounds.rs

## Purpose
This UI test exercises `clippy::inline_trait_bounds`, `clippy::multiple_bound_locations` coverage for inline trait bounds scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::inline_trait_bounds, clippy::multiple_bound_locations
- Functions: inline_simple, inline_multiple, inline_lifetime, inline_with_where, inline_with_const, inline_with_return, trait_method_inline, trait_method_default, trait_method_where, impl_method_inline, impl_method_multiple, where_only
- Structs: MyStruct, InlineStruct
- Enums: InlineEnum
- Traits: MyTrait
- Impl blocks: MyStruct, MyTrait for MyStruct
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include with_default_value, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::inline_trait_bounds)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::inline_trait_bounds, clippy::multiple_bound_locations, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 94 lines, 1681 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::inline_trait_bounds)].
- Inline comments mark expected behavior, including: Should NOT lint.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
