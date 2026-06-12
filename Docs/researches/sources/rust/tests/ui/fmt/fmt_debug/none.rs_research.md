# Research: sources/rust/tests/ui/fmt/fmt_debug/none.rs

## Purpose
This UI test targets Rust formatting machinery in `none`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
structs: Foo, Custom; enums: Baz; impls: std::fmt::Debug for Custom; functions: fmt, main; attributes: feature(fmt_debug), allow(dead_code), allow(unused), cfg(fmt_debug = "full"), cfg(fmt_debug = "none")

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/fmt_debug/none.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
run-pass execution is expected after successful compilation; compile flags: -Zfmt-debug=none

Notable harness directives: //@ compile-flags: -Zfmt-debug=none; //@ run-pass

Feature attributes under test or enabled for setup: fmt_debug
