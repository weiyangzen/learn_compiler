# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue_311.rs

## Purpose
captures a compact `jsval_layout` anonymous-field snapshot.

## Important APIs/Data Structures
module `root`, struct `jsval_layout`, and nested generated struct `jsval_layout__bindgen_ty_1`.

## Control Flow
no runtime behavior; nested anonymous field layout is compile-time checked.

## Dependencies
depends on Rust module paths and primitive placeholder `u8`.

## Integration Points
integrates anonymous union/struct field naming for historical jsval layout input.

## Risks
risk is losing the generated anonymous field type or changing the one-byte placeholder ABI.

## Test/Build Signals
layout constants assert size and alignment 1 for both nested and parent structs.
