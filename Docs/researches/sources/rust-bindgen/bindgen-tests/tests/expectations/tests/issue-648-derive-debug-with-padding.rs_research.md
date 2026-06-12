# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-648-derive-debug-with-padding.rs

## Purpose
covers derive behavior when aligned structs contain padding.

## Important APIs/Data Structures
aligned structs `NoDebug` and `ShouldDeriveDebugButDoesNot` with explicit `repr(align(64))` and defaults.

## Control Flow
defaults zero storage with `MaybeUninit`; derives are compile-time trait surface.

## Dependencies
depends on `std::mem`, `std::ptr`, and Rust alignment attributes.

## Integration Points
integrates bindgen derive-selection logic with padding and alignment-sensitive structs.

## Risks
risk is unsound or failing `Debug` derivation when padding bytes are present.

## Test/Build Signals
layout assertions for 64-byte alignment/size and trait compilation provide signals.
