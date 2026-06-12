# Research: sources/rust/tests/ui/fn/fn-traits-call-once-signature-15094.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-traits-call-once-signature-15094`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
structs: Debuger; impls: ops::FnOnce<(),> for Debuger<T>; functions: call_once, make_shower, main; types: Output; attributes: feature(fn_traits, unboxed_closures)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::{fmt, ops}; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-traits-call-once-signature-15094.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-traits-call-once-signature-15094.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Feature attributes under test or enabled for setup: fn_traits, unboxed_closures

Representative diagnostic markers: //~^ ERROR `call_once` has an incompatible type for trait; //~| NOTE expected signature `extern "rust-call" fn; //~| NOTE found signature `fn; //~| NOTE expected "rust-call" fn, found "Rust" fn
