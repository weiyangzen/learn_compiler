# Research: sources/rust/tests/ui/privacy/missing-mir-priv-bounds-2.rs

## Purpose
This privacy and visibility UI test exercises unreachable-pattern diagnostics, visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/missing-mir-priv-bounds-2.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`, `function handle`, `struct Handler`, `trait Access`, `impl PubTrHandler`, `impl Access`, `type alias bound`, `type alias and`, `type alias AccessAssoc`.
- Imports/external crates: `extern crate dep;`, `use dep::{GetUnreachable, PubTr, PubTrHandler, ToPriv, call_handler};`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ build-fail; //@ aux-crate:dep=missing-mir-priv-bounds-extern-2.rs.
- Rust dependencies are declared in-source through `extern crate dep;`, `use dep::{GetUnreachable, PubTr, PubTrHandler, ToPriv, call_handler};`.

## Integration Points
- Connects to name resolution, effective visibility computation, private-in-public checks, reexports, constructor privacy, and cross-crate metadata loading.

## Risks
- Because this is a privacy and visibility UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Visibility changes risk leaking private items across modules/crates or rejecting public APIs whose private components are intentionally allowed in context.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ build-fail`.
- Found 1 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/missing-mir-priv-bounds-2.rs` (or the corresponding UI-test shard in the Rust test harness).
