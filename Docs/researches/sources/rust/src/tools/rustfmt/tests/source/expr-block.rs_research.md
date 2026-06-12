# Research: sources/rust/src/tools/rustfmt/tests/source/expr-block.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn arrays`, `fn function_calls`, `fn macros`, `fn issue_1450`, `fn foo`, `fn combine_block`, `fn issue_1862`, `fn issue_3025`, `fn issue_1878`. Fixture metrics: 300 lines, 13 comment/doc lines, 4 macro-call occurrences detected.

## Control Flow
named functions include `arrays`, `function_calls`, `macros`, `issue_1450`, `foo`, `combine_block`, `issue_1862`, `issue_3025`, plus 1 more; match expressions provide branch-formatting coverage; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
macro calls: `baz`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `expr-block.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
