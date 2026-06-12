# Research: sources/rust/src/tools/rustfmt/tests/source/ergonomic_clones.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `mod closure_syntax`, `fn ergonomic_clone_closure_no_captures`, `fn ergonomic_clone_closure_move`, `fn ergonomic_clone_closure_use_cloned`, `fn ergonomic_clone_closure_copy`, `fn nested`, `fn with_binders`, `mod dotuse`, `fn basic_test`, `fn do_not_move_test`. Rustfmt option markers: `edition: 2018`. Fixture metrics: 73 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `ergonomic_clone_closure_no_captures`, `ergonomic_clone_closure_move`, `ergonomic_clone_closure_use_cloned`, `ergonomic_clone_closure_copy`, `nested`, `with_binders`, `basic_test`, `do_not_move_test`; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `ergonomic_clones.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `edition: 2018`.
