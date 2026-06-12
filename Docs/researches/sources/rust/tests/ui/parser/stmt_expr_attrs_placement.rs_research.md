# Research: sources/rust/tests/ui/parser/stmt_expr_attrs_placement.rs

## Purpose
This UI parser test checks where inner statement/expression attributes are rejected even with `#![feature(stmt_expr_attributes)]` enabled. It exercises tuple, block, array, match arm, and struct literal contexts to ensure the parser permits block-level inner attributes only in valid positions and emits `an inner attribute is not permitted in this context` elsewhere.

## Important APIs/Data Structures
The file contains a single `main` function and a local `MyStruct` declaration. The core syntax under test is the Rust inner attribute form `#![allow(warnings)]` embedded in expression and field positions.

## Control Flow
Compilation enters `main` and parses a sequence of `let` initializers. Each initializer places an inner attribute in a different syntactic container; comments with `//~^ ERROR` bind expected diagnostics to specific lines. The `match true { #![allow(warnings)] _ => {} }` case documents a context expected to parse differently from expression elements.

## Dependencies
The test depends only on the parser and the unstable `stmt_expr_attributes` feature gate. It has no external crates, runtime dependencies, or helper modules.

## Integration Points
It integrates with Rust's UI test harness through inline diagnostic annotations. The file is valuable for parser recovery around attributes because similar tokens can be parsed as crate or block inner attributes in other locations.

## Risks
Parser changes around expression attributes could accidentally accept invalid inner attributes inside tuple, array, or struct literal elements. Recovery changes may also shift spans, causing this test to fail even when the semantic rule remains intact.

## Test/Build Signals
This is expected to fail compilation with the annotated parser diagnostics. A passing UI run means every invalid placement still produces the expected `inner attribute is not permitted` error and the valid surrounding syntax recovers enough for later checks.
