# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-569-non-type-template-params-causing-layout-test-failures.rs

## Purpose
checks layout tests for non-type template parameter reductions.

## Important APIs/Data Structures
enum `_bindgen_ty_1`, constants for enum variants, alias `JS_Alias`, structs `JS_Base` and `JS_AutoIdVector`.

## Control Flow
defaults zero-initialize structs; constants expose enum variants.

## Dependencies
depends on Rust enum reprs and standard zeroing default pattern.

## Integration Points
integrates template instantiation layout checks with generated aliases and base-like fields.

## Risks
risk is layout-test failure from non-type template parameters and enum repr mismatches.

## Test/Build Signals
layout constants for `JS_Base` and `JS_AutoIdVector` plus enum constant compilation are the signals.
