# Research: sources/rust/tests/ui/privacy/privacy5.rs

## Purpose
This privacy and visibility UI test exercises visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/privacy5.rs`.

## Important APIs/Data Structures
- Local declarations: `function test`, `function this_crate`, `function xcrate`, `function main`, `struct A`, `struct B`, `struct C`, `struct D`, `struct constructor`, `module a`.
- Imports/external crates: `extern crate privacy_tuple_struct as other;`.

## Control Flow
- Execution or type-checking enters through `test`, `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 36 match expressions, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ aux-build:privacy_tuple_struct.rs.
- Rust dependencies are declared in-source through `extern crate privacy_tuple_struct as other;`.
- Cross-crate behavior is relevant: auxiliary crates either supply private/public items or are consumed by companion privacy tests.

## Integration Points
- Connects to name resolution, effective visibility computation, private-in-public checks, reexports, constructor privacy, and cross-crate metadata loading.

## Risks
- Because this is a privacy and visibility UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Visibility changes risk leaking private items across modules/crates or rejecting public APIs whose private components are intentionally allowed in context.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ aux-build:privacy_tuple_struct.rs`.
- Found 48 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/privacy5.rs` (or the corresponding UI-test shard in the Rust test harness).
