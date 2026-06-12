# Research: sources/rust/library/coretests/tests/alloc.rs

## Purpose

Tests `core::alloc::Layout` construction, edge cases, error reporting, debug formatting, and valid alignment acceptance.

## Important APIs and Data Structures

Important APIs are `Layout`, `NonNull`, `ptr::without_provenance_mut`, `Layout::from_size_align_unchecked`, `Layout::from_size_align`, `Layout::array`, `Layout::extend`, `Layout::repeat`, `Layout::padding_needed_for`, and `Layout::for_value_raw`.

## Control Flow

Tests create const and runtime layouts, exercise overflow and invalid-alignment cases, check layout arrays around `isize::MAX`, verify debug output, and loop through powers-of-two alignments.

## Dependencies

Depends on `core::alloc::Layout` and `core::ptr::{self, NonNull}`.

## Integration Points

Included by the coretests `tests` module tree. It validates allocation layout invariants used by allocation APIs throughout core/alloc.

## Risks

Some checks use unsafe unchecked constructors and raw pointer metadata; incorrect assumptions can mask UB-sensitive behavior. Edge cases are target-pointer-width dependent.

## Test and Build Signals

Test signal is passing `#[test]` functions for layout constants, error cases, debug format, and exhaustive valid alignment loop.
