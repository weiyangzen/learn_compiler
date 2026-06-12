# Research: sources/rust/src/tools/rustfmt/tests/source/expr-overflow-delimited.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn combine_blocklike`, `fn combine_struct_sample`, `fn combine_macro_sample`. Rustfmt option markers: `overflow_delimited_expr: true`. Fixture metrics: 155 lines, 5 comment/doc lines, 1 macro-call occurrences detected.

## Control Flow
named functions include `combine_blocklike`, `combine_struct_sample`, `combine_macro_sample`; closures are embedded in expressions or calls.

## Dependencies
macro calls: `routes`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `expr-overflow-delimited.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `overflow_delimited_expr: true`.
