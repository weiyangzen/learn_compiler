# Research: sources/rust/compiler/rustc_query_impl/Cargo.toml

## Purpose

This manifest defines the `rustc_query_impl` crate, which implements rustc query plumbing and diagnostics.

## Important APIs and Data Structures

- Package name: `rustc_query_impl`.
- Version: `0.0.0`.
- Edition: `2024`.
- Dependencies include `measureme`, `tracing`, and rustc internal crates such as `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_macros`, `rustc_middle`, `rustc_serialize`, `rustc_span`, and `rustc_thread_pool`.

## Control Flow

Cargo uses this manifest to compile query implementation code with profiling, diagnostics, serialization, and threading dependencies. The manifest itself has no runtime control flow.

## Dependencies

The dependency block is tidy-alphabetized and mixes crates.io dependencies with local rustc path dependencies.

## Integration Points

The listed query implementation files rely on this manifest for access to dep-graph types, diagnostic derives, query caches, arenas, and query execution support.

## Risks

Query implementation is tightly coupled to rustc internals. Dependency or edition changes can break generated query code, diagnostics, or dep-graph integration.

## Test and Build Signals

The main signal is successful compilation of `rustc_query_impl`. Manifest checks should preserve tidy ordering and ensure all derive/profiling/query dependencies remain available.
