# Research: sources/rust/src/tools/rustfmt/tests/source/const_generics.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `struct Message`, `struct RectangularArray`, `const WIDTH`, `const HEIGHT`, `fn main`, `const X`, `fn foo`, `const Y`, `static Z`, `struct Foo`, `type Foo`, `const N`, `trait Foo`, `const ASD`, `fn const_generics_on_params`, `const BBBB`, plus 1 more. Fixture metrics: 44 lines, 4 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `main`, `foo`, `const_generics_on_params`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `const_generics.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
