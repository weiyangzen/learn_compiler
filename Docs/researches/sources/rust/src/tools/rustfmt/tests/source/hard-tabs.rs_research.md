# Research: sources/rust/src/tools/rustfmt/tests/source/hard-tabs.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn main`, `fn foo`, `fn generic`, `impl Foo`. Rustfmt option markers: `normalize_comments: true`, `wrap_comments: true`, `hard_tabs: true`. Fixture metrics: 84 lines, 12 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `main`, `foo`, `generic`; match expressions provide branch-formatting coverage; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `hard-tabs.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`, `wrap_comments: true`, `hard_tabs: true`.
