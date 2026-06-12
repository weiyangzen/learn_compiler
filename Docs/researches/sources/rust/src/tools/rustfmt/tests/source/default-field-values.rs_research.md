# Research: sources/rust/src/tools/rustfmt/tests/source/default-field-values.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `struct Foo`, `struct Foo2`. Fixture metrics: 18 lines, 1 comment/doc lines, 1 macro-call occurrences detected.

## Control Flow
conditional or loop syntax exercises block layout.

## Dependencies
macro calls: `a_macro`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `default-field-values.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
