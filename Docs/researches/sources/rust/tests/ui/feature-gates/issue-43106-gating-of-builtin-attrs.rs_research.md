# Research: sources/rust/tests/ui/feature-gates/issue-43106-gating-of-builtin-attrs.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `issue-43106-gating-of-builtin-attrs`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
structs: StructForDeprecated; traits: Tr; impls: S, Tr for S; functions: inside_tr_no_default, inside_tr_default, inside_abc_123, should_always_link, main; attributes: warn(unused_attributes, unknown_lints), warn(x5400), allow(x5300), forbid(x5200), deny(x5100), link(name = "x"), feature(rust1), no_mangle, and 2 more

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
core/no_core surface; foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-builtin-attrs.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-builtin-attrs.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
check-pass compile success is expected; expected diagnostics are encoded inline (461 diagnostic marker(s))

Notable harness directives: //@ check-pass

Feature attributes under test or enabled for setup: rust1, x0600

Representative diagnostic markers: //~ NOTE not an `extern` block; //~^ NOTE the lint level is defined here; //~| NOTE the lint level is defined here; //~ WARN unknown lint: `x5400`; //~ WARN unknown lint: `x5300`; //~ WARN unknown lint: `x5200`; plus 44 more
