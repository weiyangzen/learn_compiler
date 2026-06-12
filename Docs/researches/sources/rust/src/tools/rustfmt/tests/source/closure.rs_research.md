# Research: sources/rust/src/tools/rustfmt/tests/source/closure.rs

## Purpose
Rustfmt closure-formatting fixture covering closures in expressions, macros, labels, and block contexts.

## Important APIs/Data Structures
Declared Rust items: `fn main`, `fn issue311`, `fn issue863`, `fn issue934`, `fn eq_expr`, `fn foo`, `fn issue1405`, `fn issue1466`, `fn issue470`, `impl Foo`, `fn bar`, `fn issue1329`, `fn issue325`, `fn issue1697`, `fn issue1694`, `fn issue1713`, plus 5 more. Rustfmt option markers: `normalize_comments: true`. Fixture metrics: 223 lines, 6 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `main`, `issue311`, `issue863`, `issue934`, `eq_expr`, `foo`, `issue1405`, `issue1466`, plus 12 more; match expressions provide branch-formatting coverage; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `closure.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`.
