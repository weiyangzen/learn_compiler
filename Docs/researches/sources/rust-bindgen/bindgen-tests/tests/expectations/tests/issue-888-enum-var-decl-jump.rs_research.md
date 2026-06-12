# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-888-enum-var-decl-jump.rs

## Purpose
guards declaration ordering when a namespaced extern variable refers to an enum declared later.

## Important APIs/Data Structures
module `root::Halide`, struct `Type`, extern static mut `Type_b: root::a`, and enum `a`.

## Control Flow
no Rust runtime path; unsafe access to `Type_b` would cross extern linkage.

## Dependencies
depends on nested modules, `#[link_name]`, and Rust's ability to resolve later module items.

## Integration Points
integrates bindgen declaration traversal for enum variable declarations in Halide-like namespaces.

## Risks
risk is emitting the enum too late for codegen assumptions, wrong extern variable type, or mangled-name drift.

## Test/Build Signals
layout constants for `Type` and compilation of `Type_b: root::a` are the signals.
