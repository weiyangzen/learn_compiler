# Research: sources/rust-clippy/tests/ui/crashes/auxiliary/proc_macro_crash.rs

## Purpose

This Clippy UI fixture exercises auxiliary crate or module fixture used by crash regression `proc_macro_crash`. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn macro_test`.
- Important exercised APIs include vector collections, `Clone`/`Copy` behavior.

## Control Flow

- The exercised control-flow forms include if/else branches.
- Representative control/test lines: line 19: `TokenTree::Ident(Ident::new("if", Span::call_site())),`.

## Dependencies

- Local/import dependencies: `extern crate `proc_macro``, `use `proc_macro::{Delimiter, Group, Ident, Span, TokenStream, TokenTree}``, `use `= Group::new(Delimiter::Brace, TokenStream::new())``.

## Integration Points

- Located in Clippy UI test tree at `crashes/auxiliary/proc_macro_crash.rs`, so compiletest treats it as an individual UI fixture.
- This is an auxiliary support file; parent UI tests bring it in through `aux-build`, `extern crate`, or `#[path]` rather than running it as the main scenario.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 0.

