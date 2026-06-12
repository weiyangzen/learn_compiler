# Research: sources/rust/tests/ui/feature-gates/removed-features-note-version-and-pr-issue-141619.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `removed-features-note-version-and-pr-issue-141619`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main; attributes: deny(invalid_doc_attributes), feature(external_doc), doc(include("README.md"))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/removed-features-note-version-and-pr-issue-141619.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/removed-features-note-version-and-pr-issue-141619.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: external_doc

Representative diagnostic markers: //~ ERROR feature has been removed; //~ ERROR unknown `doc` attribute `include`
