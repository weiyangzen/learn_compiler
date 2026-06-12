# Research: sources/rust/tests/ui/panic-handler/auxiliary/weak-lang-items.rs

## Purpose

`sources/rust/tests/ui/panic-handler/auxiliary/weak-lang-items.rs` is a Rust UI test for panic handler lang item validation in no_std/no_core contexts. As a default UI compile test, `weak-lang-items.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `no_std`, and `Option`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `drop`, and `foo`; structs: `A`; mods: `std`.

Important attributes are `no_std`, and `crate_type = "rlib"`.

Imports include `core::{option, fmt}`.

Semantic focus terms are `no_std`, and `Option`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `drop`, and `foo` supplying the interesting bodies. The resulting compiletest mode is a default UI compile test.

## Dependencies

This test depends on standard or crate imports `core::{option, fmt}`; core/lang-item availability instead of the full standard library.

## Integration Points

It integrates with lang-item collection, panic handler validation, no_std crate checking, and diagnostic tests for invalid handlers.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

Compiletest directives include `no-prefer-dynamic`. Useful signals: compiletest should classify this as a default UI compile test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
