# Research: sources/rust/src/tools/rustfmt/tests/source/fn-custom-2.rs

## Purpose
Function-signature and body-formatting fixture for rustfmt, covering parameter layout, custom formatting, and single-line decisions.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `fn bar`, `fn baz`, `fn qux`, `impl Foo`, `struct Foo`. Fixture metrics: 35 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`, `bar`, `baz`, `qux`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `fn-custom-2.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
