# Research: sources/rust/tests/ui/drop/drop_elaboration_with_errors.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: can't use build-fail, because this also fails check-fail, but the ICE from #120787 only reproduces on build-fail.

## Important APIs/Data Structures
Primary Rust items: `struct Foo`, `type Tait`, `fn ice_cold`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: compile-flags: --emit=mir.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1. Representative annotations: ERROR: mismatched types. Build/test controls: compile-flags: --emit=mir.
