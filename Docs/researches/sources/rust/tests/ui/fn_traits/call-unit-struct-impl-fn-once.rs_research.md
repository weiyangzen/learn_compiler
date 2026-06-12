# Research: sources/rust/tests/ui/fn_traits/call-unit-struct-impl-fn-once.rs

## Purpose
This UI test targets manual or structural use of the Fn/FnMut/FnOnce call traits in `call-unit-struct-impl-fn-once`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
structs: Test; impls: FnOnce<(u32, u32)> for Test; functions: call_once, main; types: Output; attributes: feature(unboxed_closures), feature(fn_traits)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn_traits/call-unit-struct-impl-fn-once.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ run-pass

Feature attributes under test or enabled for setup: unboxed_closures, fn_traits
