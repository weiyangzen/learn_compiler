# Research: sources/rust/tests/ui/fmt/fmt_debug/full.rs

## Purpose
This UI test targets Rust formatting machinery in `full`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
structs: Foo; functions: main; attributes: feature(fmt_debug), allow(dead_code), allow(unused)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/fmt_debug/full.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
run-pass execution is expected after successful compilation; compile flags: -Zfmt-debug=full

Notable harness directives: //@ compile-flags: -Zfmt-debug=full; //@ run-pass

Feature attributes under test or enabled for setup: fmt_debug
