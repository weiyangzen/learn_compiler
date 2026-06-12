# Research: sources/rust/src/tools/rustfmt/tests/source/fn-custom-7.rs

## Purpose
Function-signature and body-formatting fixture for rustfmt, covering parameter layout, custom formatting, and single-line decisions.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `trait Test`, `fn bar`. Rustfmt option markers: `normalize_comments: true`, `fn_params_layout: Vertical`, `brace_style: AlwaysNextLine`. Fixture metrics: 24 lines, 6 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`, `bar`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `fn-custom-7.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`, `fn_params_layout: Vertical`, `brace_style: AlwaysNextLine`.
