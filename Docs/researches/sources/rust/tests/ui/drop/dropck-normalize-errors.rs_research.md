# Research: sources/rust/tests/ui/drop/dropck-normalize-errors.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: Test that we don't ICE when computing the drop types for [nll]~| ERROR the trait bound

## Important APIs/Data Structures
Primary Rust items: `trait Decode`, `trait NonImplementedTrait`, `struct NonImplementedStruct`, `struct ADecoder`, `fn make_a_decoder`, `struct B`, `struct BDecoder`, `fn main`, `impl Decode<'a> for B`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
Compiletest directives: ignore-compare-mode-polonius (explicit revisions); revisions: nll polonius; [polonius] compile-flags: -Zpolonius=next.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
Expected diagnostic annotations: ERROR=3. Representative annotations: ERROR: the trait bound; ERROR: the trait bound; ERROR: the trait bound. Build/test controls: ignore-compare-mode-polonius (explicit revisions); revisions: nll polonius; [polonius] compile-flags: -Zpolonius=next.
