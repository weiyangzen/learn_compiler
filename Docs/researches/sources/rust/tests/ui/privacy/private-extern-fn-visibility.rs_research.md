# Research: sources/rust/tests/ui/privacy/private-extern-fn-visibility.rs

## Purpose
This privacy and visibility UI test exercises visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/private-extern-fn-visibility.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`.
- Imports/external crates: `extern crate private_extern_fn as foo;`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 1 unsafe blocks/calls, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ aux-build:private-extern-fn.rs.
- Rust dependencies are declared in-source through `extern crate private_extern_fn as foo;`.
- Cross-crate behavior is relevant: auxiliary crates either supply private/public items or are consumed by companion privacy tests.

## Integration Points
- Connects to name resolution, effective visibility computation, private-in-public checks, reexports, constructor privacy, and cross-crate metadata loading.

## Risks
- Because this is a privacy and visibility UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Visibility changes risk leaking private items across modules/crates or rejecting public APIs whose private components are intentionally allowed in context.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ aux-build:private-extern-fn.rs`.
- Found 1 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/private-extern-fn-visibility.rs` (or the corresponding UI-test shard in the Rust test harness).
