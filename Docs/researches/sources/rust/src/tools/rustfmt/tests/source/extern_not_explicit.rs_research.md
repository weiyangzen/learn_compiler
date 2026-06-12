# Research: sources/rust/src/tools/rustfmt/tests/source/extern_not_explicit.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn some_fn`, `fn sup`, `type funky_func`, `fn`, `const JSJitInfo`. Rustfmt option markers: `force_explicit_abi: false`. Fixture metrics: 14 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `some_fn`, `sup`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `extern_not_explicit.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `force_explicit_abi: false`.
