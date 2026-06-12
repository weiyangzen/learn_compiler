# Research: sources/rustfmt/tests/source/unsafe-mod.rs

## Purpose

This fixture documents syntactically accepted but semantically unsupported `unsafe mod` and `unsafe extern "C++"` forms under disabled cfg attributes.

## Important APIs and Data Structures

Important elements are `#[cfg(any())]`, `unsafe mod m { }`, and `unsafe extern "C++" { }`.

## Control Flow

Because both items are behind `cfg(any())`, the test is focused on parser/formatter tolerance. Rustfmt still needs to parse and normalize whitespace without relying on semantic validity.

## Dependencies

It depends on rustfmt's item parser, cfg attribute preservation, and extern block formatting.

## Integration Points

The fixture integrates with syntax resilience tests for rustfmt, guarding behavior for code that rustc can parse even if it later rejects semantically.

## Risks

Risks include rustfmt rejecting parseable syntax too early or rewriting cfg-disabled unsupported forms into misleading output.

## Test and Build Signals

Signals are rustfmt fixture comparisons and absence of parse failures for cfg-disabled unsafe module/extern forms.
