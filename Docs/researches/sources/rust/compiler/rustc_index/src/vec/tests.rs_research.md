# Research: sources/rust/compiler/rustc_index/src/vec/tests.rs

## Purpose

This file tests the `newtype_index!` integration used with `IndexVec` and validates compact layout and range iteration for a generated typed index.

## Important APIs/Data Structures

The test defines `MyIdx` with `crate::newtype_index!`, using `#[orderable]` and a custom `#[max]`. It then checks `MyIdx::from_u32`, ordinary ranges over `MyIdx`, `rev`, `count`, and `size_hint`.

## Control Flow

The macro expands `MyIdx`; tests then inspect type sizes and collect typed ranges forward and backward. The size test nests `Option<MyIdx>` repeatedly to validate niche optimization up to the reserved values.

## Dependencies

The file imports the current crate as `rustc_index` so macro expansion can reference `rustc_index::Idx`. It depends on the macro crate and nightly orderable support for range iteration.

## Integration Points

These tests protect the contract between `rustc_index_macros` and `rustc_index`, particularly generated `Idx`, ordering, and step behavior expected by typed containers.

## Risks

Layout assumptions are target- and feature-sensitive. Changing default maximum values or pattern-type layout could alter nested `Option` sizes.

## Test/Build Signals

Passing tests signal that macro-generated indices remain 4 bytes, nested option niche packing works up to the expected depth, and typed ranges behave like ordinary integer ranges.
