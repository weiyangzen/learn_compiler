# Research: sources/rust/src/tools/rustfmt/tests/source/control-brace-style-always-next-line.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn main`. Rustfmt option markers: `control_brace_style: AlwaysNextLine`. Fixture metrics: 44 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `main`; match expressions provide branch-formatting coverage; conditional or loop syntax exercises block layout.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `control-brace-style-always-next-line.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `control_brace_style: AlwaysNextLine`.
