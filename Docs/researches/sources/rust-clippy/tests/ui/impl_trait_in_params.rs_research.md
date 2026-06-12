# Research: sources/rust-clippy/tests/ui/impl_trait_in_params.rs

## Purpose
This UI test exercises `clippy::impl_trait_in_params` coverage for impl trait in params scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::impl_trait_in_params
- Functions: a, c, b, e, d, t, tt, h, i, j, k, main
- Structs: S
- Traits: Trait, AnotherTrait, Public, Private
- Impl blocks: S, Public for S
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(unused)]; #![warn(clippy::impl_trait_in_params)]
- Compiletest directives: no-rustfix: has placeholders

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::impl_trait_in_params, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 50 lines, 1005 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: no-rustfix: has placeholders.
- Lint levels are declared with crate attributes, including #![allow(unused)]; #![warn(clippy::impl_trait_in_params)].
- Inline comments mark expected behavior, including: Should warn; Shouldn't warn; See test in ui-toml for a case where avoid-breaking-exported-api is set to false; This shouldn't lint.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
