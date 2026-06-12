# Research: sources/rust/library/core/src/slice/sort/mod.rs

## Purpose
Defines the top-level module structure for core slice sorting. It groups stable sorting, unstable sorting, shared helpers, and `select_nth_unstable` support under `slice::sort`.

## Important APIs/data structures
The file exposes `pub mod stable` and `pub mod unstable`, and crate-private `select` and `shared` modules. It contains no functions or data structures itself.

## Control flow
There is no runtime control flow. The module tree determines which implementation files are available to slice methods and to each other.

## Dependencies
This file has no imports. Its dependencies are purely module declarations resolved by Rust module loading.

## Integration points
`stable` and `unstable` are the public implementation modules used by slice sorting APIs. `select` provides partition-at-index behavior reused by unstable partial sorting. `shared` provides run detection, pivot choice, and small-sort helpers used by both stable and unstable implementations.

## Risks
Changing visibility here can expose or hide core implementation details. Removing crate-private modules breaks internal references from stable/unstable sorting and selection code.

## Test/build signals
This module should be validated by compiling the core library. There are no local tests, feature gates, or cfg branches in the file.
