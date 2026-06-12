# Research: sources/rust/tests/ui/fn/error-recovery-mismatch.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `error-recovery-mismatch`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: A; functions: y, call, fold, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/error-recovery-mismatch.rs`; paired stderr baseline `sources/rust/tests/ui/fn/error-recovery-mismatch.stderr`; edition coverage 2015

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (6 diagnostic marker(s))

Notable harness directives: //@ edition:2015

Representative diagnostic markers: //~^ ERROR unexpected `self` parameter in function; //~| ERROR expected one of `)` or `,`, found `.`; //~| ERROR identifier `self` is bound more than once in this parameter list; //~| WARNING anonymous parameters are deprecated; //~| WARNING this is accepted in the current edition; //~| ERROR the placeholder `_` is not allowed within types
