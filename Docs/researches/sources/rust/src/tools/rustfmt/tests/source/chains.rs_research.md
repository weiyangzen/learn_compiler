# Research: sources/rust/src/tools/rustfmt/tests/source/chains.rs

## Purpose
Rustfmt chain-formatting fixture covering method chains, field accesses, try operators, closures, and comments across awkward line breaks.

## Important APIs/Data Structures
Declared Rust items: `fn main`, `fn floaters`, `fn is_replaced_content`, `fn issue587`, `fn try_shorthand`, `fn issue_1004`, `fn issue1392`, `impl Settings`, `fn save`, `fn issue2126`, `struct arant`, `struct variant`, `impl Foo`, `fn from_ast`, `fn issue2415`, `impl issue_2786`, plus 3 more. Rustfmt option markers: `use_small_heuristics: Off`. Fixture metrics: 266 lines, 15 comment/doc lines, 3 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `main`, `floaters`, `is_replaced_content`, `issue587`, `try_shorthand`, `issue_1004`, `issue1392`, `save`, plus 6 more; match expressions provide branch-formatting coverage; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
macro calls: `write`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `chains.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `use_small_heuristics: Off`.
