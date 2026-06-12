# Research: sources/rust/tests/ui/feature-gates/issue-43106-gating-of-builtin-attrs-error.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `issue-43106-gating-of-builtin-attrs-error`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
structs: S; traits: Tr; functions: main; macros: m; attributes: repr(), no_mangle, repr(C), repr(Rust)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-builtin-attrs-error.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-builtin-attrs-error.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (67 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR:  `#[macro_export]` attribute cannot be used on crates; //~^ ERROR: `#[rustc_main]` attribute cannot be used on crates; //~| ERROR: use of an internal attribute [E0658]; //~| NOTE: the `#[rustc_main]` attribute is an internal implementation detail that will never be stable; //~| NOTE: the `#[rustc_main]` attribute is used internally to specify test entry point function; //~^ ERROR: `repr` attribute cannot be used at crate level; plus 28 more
