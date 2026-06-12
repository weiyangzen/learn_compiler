# Research: sources/rust/tests/ui/coverage-attr/allowed-positions.rs

## Purpose
This UI test provides coverage attribute UI coverage for allowed positions. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn trait_method`, `fn trait_method_with_default`, `fn trait_assoc_fn`, `fn constrain_assoc_type`, `fn method`, `fn assoc_fn`, `fn foreign_fn`, `fn main`, `struct MyStruct`, `trait MyTrait`, `trait HasAssocType`, `type MyTypeAlias`, `type TraitAssocType`, `type T`, `static/const TRAIT_ASSOC_CONST`, `static/const X`, `impl MyTrait for ()`, `impl HasAssocType for ()`.
- Notable attributes/features: `coverage(..)`, `coverage(off)`.
- Test expectation surface: `negative UI diagnostics` with 1 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(coverage_attribute)]`
- `#![feature(extern_types)]`
- `#![feature(impl_trait_in_assoc_type)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coverage-attribute tests are tightly coupled to parser/lint diagnostics and allowed-position rules.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 1 marker(s), including ~^ ERROR attributes on expressions are experimental [E0658].
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
