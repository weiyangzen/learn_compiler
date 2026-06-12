# Research: sources/rust/tests/ui/editions/async-block-2015.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `async-block-2015.rs` (async block 2015). It carries expected diagnostics such as `ERROR `async fn` is not permitted in Rust 2015`, `NOTE to use `async fn`, switch to Rust 2018 or later`, `HELP pass `--edition 2024` to `rustc``, plus 7 more.

## Important APIs/Data Structures
- Functions/methods: `foo`, `main`.
- Expected diagnostics: `ERROR `async fn` is not permitted in Rust 2015`, `NOTE to use `async fn`, switch to Rust 2018 or later`, `HELP pass `--edition 2024` to `rustc``, `NOTE for more on editions, read https://doc.rust-lang.org/edition-guide`, `ERROR cannot find struct, variant or union type `async` in this scope`, `NOTE `async` blocks are only allowed in Rust 2018 or later`, `ERROR expected identifier, found keyword `let``, `NOTE expected identifier, found keyword`, plus 2 more.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 10 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `edition:2015`.
- Expected diagnostics are part of the pass condition: 10 marker(s) are present.
- The source has 31 line(s), so review should focus on the local regression rather than broad project behavior.
