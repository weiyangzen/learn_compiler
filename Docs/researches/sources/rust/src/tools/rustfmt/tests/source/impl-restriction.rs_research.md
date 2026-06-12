# Research: sources/rust/src/tools/rustfmt/tests/source/impl-restriction.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `trait Foo`, `impl`, `trait Bar`, `trait Baz`, `const trait`, `trait QuxAuto`, `trait QuxUnsafe`, `const unsafe`, `trait QuxConstUnsafe`. Fixture metrics: 42 lines, 0 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `impl-restriction.rs`.

## Risks
main risk is treating the file as production code and removing odd spacing that rustfmt needs as fixture input.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
