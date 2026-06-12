# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/indentation.rs

## Purpose

`common/indentation.rs` provides a tiny formatting helper for generated source code.

## Important APIs/Data Structures

The core data structure is `Indentation(u32)`, with methods `nested` and `nest_by`, plus a `Display` implementation that writes four spaces per level.

## Control Flow

Generator code passes `Indentation` values down recursive or nested output paths, and formatting calls render the appropriate leading spaces in generated Rust arrays, loops, and build scripts.

## Dependencies

Dependencies are only standard formatting traits.

## Integration Points

It integrates with `argument.rs`, `gen_rust.rs`, and `intrinsic_helpers.rs` to keep generated files readable enough for debugging.

## Risks

Risks are minimal; formatting is cosmetic, though inconsistent indentation can make generated-code failures harder to inspect.

## Test/Build Signals

Build/test signals are generated files with stable indentation and no formatting-related syntax issues around nested blocks or arrays.
