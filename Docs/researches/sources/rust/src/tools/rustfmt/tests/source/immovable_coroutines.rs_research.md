# Research: sources/rust/src/tools/rustfmt/tests/source/immovable_coroutines.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `static`. Fixture metrics: 8 lines, 0 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`; closures are embedded in expressions or calls.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `immovable_coroutines.rs`.

## Risks
main risk is treating the file as production code and removing odd spacing that rustfmt needs as fixture input.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
