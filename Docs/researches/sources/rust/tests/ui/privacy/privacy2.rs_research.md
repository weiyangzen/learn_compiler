# Research: sources/rust/tests/ui/privacy/privacy2.rs

## Purpose
This privacy and visibility UI test exercises visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/privacy2.rs`.

## Important APIs/Data Structures
- Local declarations: `function foo`, `function test1`, `function test2`, `function main`, `module bar`, `module glob`.
- Imports/external crates: `use crate::foo;`, `use bar::foo;`, `use bar::glob::foo;`.
- Crate attributes/features: `#![feature(no_core)]`.

## Control Flow
- Execution or type-checking enters through `foo`, `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 1 pattern alternations, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ compile-flags: -Zdeduplicate-diagnostics=yes; //@ dont-require-annotations: NOTE.
- Rust dependencies are declared in-source through `use crate::foo;`, `use bar::foo;`, `use bar::glob::foo;`.

## Integration Points
- Connects to name resolution, effective visibility computation, private-in-public checks, reexports, constructor privacy, and cross-crate metadata loading.

## Risks
- Because this is a privacy and visibility UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Visibility changes risk leaking private items across modules/crates or rejecting public APIs whose private components are intentionally allowed in context.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ compile-flags: -Zdeduplicate-diagnostics=yes`.
- Found 4 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/privacy2.rs` (or the corresponding UI-test shard in the Rust test harness).
