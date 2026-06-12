# Research: sources/rust/src/tools/rustfmt/tests/source/chains_with_comment.rs

## Purpose
Rustfmt chain-formatting fixture covering method chains, field accesses, try operators, closures, and comments across awkward line breaks.

## Important APIs/Data Structures
Declared Rust items: `fn main`, `impl Foo`, `fn dirty_rev_dep_graph`, `fn foo`. Fixture metrics: 121 lines, 21 comment/doc lines, 3 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `main`, `dirty_rev_dep_graph`, `foo`; closures are embedded in expressions or calls.

## Dependencies
macro calls: `crate_version`, `trace`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `chains_with_comment.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
