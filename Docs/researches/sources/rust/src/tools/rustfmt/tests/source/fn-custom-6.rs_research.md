# Research: sources/rust/src/tools/rustfmt/tests/source/fn-custom-6.rs

## Purpose
Function-signature and body-formatting fixture for rustfmt, covering parameter layout, custom formatting, and single-line decisions.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `fn bar`, `trait Test`. Rustfmt option markers: `brace_style: PreferSameLine`. Fixture metrics: 40 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`, `bar`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `fn-custom-6.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `brace_style: PreferSameLine`.
