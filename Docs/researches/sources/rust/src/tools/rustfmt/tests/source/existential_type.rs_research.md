# Research: sources/rust/src/tools/rustfmt/tests/source/existential_type.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `type Adder`, `impl Fn`, `type Adderrr`, `impl Foo`, `type E`, `impl Trait`, `type Adder_without_impl`, `type Adderrr_without_impl`. Fixture metrics: 23 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
conditional or loop syntax exercises block layout.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `existential_type.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
