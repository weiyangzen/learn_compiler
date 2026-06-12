# Research: sources/rust/src/tools/rustfmt/tests/source/fn-custom.rs

## Purpose
Function-signature and body-formatting fixture for rustfmt, covering parameter layout, custom formatting, and single-line decisions.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `impl Foo`. Rustfmt option markers: `fn_params_layout: Compressed`. Fixture metrics: 13 lines, 3 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `fn-custom.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `fn_params_layout: Compressed`.
