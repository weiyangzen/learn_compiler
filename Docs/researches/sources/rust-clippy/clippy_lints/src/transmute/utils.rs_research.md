# Research: sources/rust-clippy/clippy_lints/src/transmute/utils.rs

## Purpose
Provides shared layout comparison support for transmute lints.

## Important APIs/Data Structures
`is_layout_incompatible` normalizes two types, queries layouts, and compares size plus ABI alignment.

## Control Flow
The helper attempts normalization and layout for both types in the current typing environment. If all queries succeed, it returns whether size or ABI alignment differs; otherwise it returns false.

## Dependencies
Uses `LateContext`, rustc type normalization, `layout_of`, and `Unnormalized::new_wip`.

## Integration Points
Currently consumed by `unsound_collection_transmute.rs` to compare generic collection arguments.

## Risks
Unknown layout is treated as compatible, which avoids false positives but can hide real unsoundness for opaque, generic, or layout-query-failing types.

## Test/Build Signals
Tests should indirectly cover successful and failing layout queries through collection transmute cases. Build signal is compatibility with rustc layout query APIs.
