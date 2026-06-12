# Research: sources/rust/src/build_helper/src/targets.rs

## Purpose

This module answers whether a target tuple supports the Rust standard library in the context of helper tooling.

## Important APIs and Data Structures

The public API is `target_supports_std(target_tuple: &str) -> bool`. It currently uses target tuple matching to classify targets without `std` support.

## Control Flow

Callers pass a target triple, and the function returns a boolean used to gate standard-library-dependent work. The logic is intentionally simple and centralized rather than scattered across callers.

## Dependencies

It depends on Rust target tuple naming conventions and the set of no-std/bare-metal targets known to the repository.

## Integration Points

Bootstrap and helper scripts can use this to decide whether to build/test `std`, skip tests, or select target-specific flows.

## Risks

The target list can go stale as new targets are added or existing targets gain/lose std support. A false positive may schedule impossible builds; a false negative may skip valid coverage.

## Test and Build Signals

Signals are correct behavior for target build matrices, no unexpected std build attempts for bare-metal targets, and updates alongside target specification changes.
