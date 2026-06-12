# Research: sources/rust/src/tools/rustfmt/tests/source/fn_args_indent-block.rs

## Purpose
Function-signature and body-formatting fixture for rustfmt, covering parameter layout, custom formatting, and single-line decisions.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `fn bar`, `trait Test`. Rustfmt option markers: `normalize_comments: true`. Fixture metrics: 77 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`, `bar`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `fn_args_indent-block.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`.
