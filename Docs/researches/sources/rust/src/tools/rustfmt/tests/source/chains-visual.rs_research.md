# Research: sources/rust/src/tools/rustfmt/tests/source/chains-visual.rs

## Purpose
Rustfmt chain-formatting fixture covering method chains, field accesses, try operators, closures, and comments across awkward line breaks.

## Important APIs/Data Structures
Declared Rust items: `fn main`, `fn floaters`, `fn is_replaced_content`, `fn issue587`, `fn issue_1389`, `fn issue1217`, `fn issue1236`, `fn issue1434`, `fn issue2264`. Rustfmt option markers: `indent_style: Visual`. Fixture metrics: 158 lines, 7 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `main`, `floaters`, `is_replaced_content`, `issue587`, `issue_1389`, `issue1217`, `issue1236`, `issue1434`, plus 1 more; match expressions provide branch-formatting coverage; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `chains-visual.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `indent_style: Visual`.
