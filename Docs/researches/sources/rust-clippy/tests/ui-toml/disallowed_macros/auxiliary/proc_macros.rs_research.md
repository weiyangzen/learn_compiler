# Research: sources/rust-clippy/tests/ui-toml/disallowed_macros/auxiliary/proc_macros.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
functions: `derive`; crate/item attributes include `proc_macro_derive(Derive)`.

## Control Flow
control flow is minimal; compile-test value comes from declarations and static analysis-visible syntax.

## Dependencies
uses `proc_macro::Delimiter::{Brace, Bracket, Parenthesis}`, `proc_macro::Spacing::{Alone, Joint}`, and `proc_macro::{Group, Ident, Punct, Span, TokenStream, TokenTree as TT}`; extern crates `proc_macro`.

## Integration Points
runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 1143 bytes across 29 lines.
