# Research: sources/rust-clippy/clippy_lints/src/serde_api.rs

## Purpose
This file implements `SERDE_API_MISUSE`, currently checking one serde visitor misuse: implementing `Visitor::visit_string` without also implementing `Visitor::visit_str`.

## Important APIs/Data Structures
The pass is `SerdeApi`. It scans trait impl items and records spans for methods named `visit_str` and `visit_string`.

## Control Flow
`check_item` matches impl blocks with a trait. If the trait path resolves to `serde::de::Visitor`, it iterates the impl items. If `visit_string` is present and `visit_str` is absent, it emits a correctness lint at the `visit_string` span.

## Dependencies
It uses Clippy path matching for `SERDE_DE_VISITOR`, symbol names, HIR item/impl structures, and span lint diagnostics.

## Integration Points
The lint is a narrow serde-specific late item pass. It depends on Clippy's canonical path table to identify serde's visitor trait even through crate resolution.

## Risks
The lint assumes serde visitor best practice; exotic visitors might intentionally accept owned strings only, but serde usually routes borrowed strings through `visit_str`.

## Test/Build Signals
Tests should cover visitor impls with both methods, only `visit_string`, only `visit_str`, unrelated traits with same method names, path aliases, and macro-generated impls. Build risks include path constants or item-name APIs.
