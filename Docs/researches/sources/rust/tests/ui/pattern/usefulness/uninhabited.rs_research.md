# Research: sources/rust/tests/ui/pattern/usefulness/uninhabited.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises unreachable-pattern diagnostics, slice/array pattern coverage, visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/uninhabited.rs`.

## Important APIs/Data Structures
- Local declarations: `function assert_empty`, `function assert_non_empty`, `function main`, `struct Struct1`, `struct Struct2`, `struct can`, `struct SometimesEmptyStruct`, `struct SecretlyUninhabited`, `struct AlsoSecretlyUninhabited`, `struct VerySecretlyUninhabited`, `enum Void`, `enum Enum2`, `enum Enum3`, `enum Enum4`, `enum can`, `enum SometimesEmptyEnum`, `union Union`, `const _`, and 8 more.
- Imports/external crates: `extern crate empty;`, `use super::*;`.
- Crate attributes/features: `#![feature(never_type)]`, `#![deny(unreachable_patterns)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 4 match expressions, 27 macros, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ check-pass; //@ edition: 2024; //@ aux-build:empty.rs.
- Rust dependencies are declared in-source through `extern crate empty;`, `use super::*;`.
- Cross-crate behavior is relevant: auxiliary crates either supply private/public items or are consumed by companion privacy tests.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- Found 3 compiletest directive(s), including `//@ check-pass`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to type-check successfully without codegen/run requirements.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/uninhabited.rs` (or the corresponding UI-test shard in the Rust test harness).
