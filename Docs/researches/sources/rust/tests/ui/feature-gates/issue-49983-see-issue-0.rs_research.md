# Research: sources/rust/tests/ui/feature-gates/issue-49983-see-issue-0.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `issue-49983-see-issue-0`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main; attributes: allow(unused_imports)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates core; core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/issue-49983-see-issue-0.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/issue-49983-see-issue-0.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR use of unstable library feature
