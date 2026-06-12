# Research: sources/rust/src/tools/rustfmt/tests/source/dyn_trait.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn main`, `trait MyTrait`, `fn method`, `fn f1`, `trait Very_______________________Long__________________Name_______________________________Trait`, `fn f2`. Fixture metrics: 20 lines, 4 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `main`, `method`, `f1`, `f2`; conditional or loop syntax exercises block layout.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `dyn_trait.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
