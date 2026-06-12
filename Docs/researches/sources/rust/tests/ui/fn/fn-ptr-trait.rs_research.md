# Research: sources/rust/tests/ui/fn/fn-ptr-trait.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-ptr-trait`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: Foo; impls: Foo for Vec<T> where T: FnPtr; functions: main; attributes: feature(fn_ptr_trait)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
imports std::marker::FnPtr; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-ptr-trait.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ check-pass

Feature attributes under test or enabled for setup: fn_ptr_trait
