# Research: sources/rust/compiler/rustc_middle/src/util/mod.rs

## Purpose
This module is a small utility namespace for rustc_middle. It exposes the `bug` submodule and defines an aggregate `Providers` struct for query, extern-query, and hook provider groups.

## Important APIs/data structures
`pub mod bug` makes the bug macro support functions available to the crate. `Providers` contains `queries: crate::queries::Providers`, `extern_queries: crate::queries::ExternProviders`, and `hooks: crate::hooks::Providers`. It derives `Default`, `Copy`, and `Clone`.

## Control flow
There is no runtime control flow beyond data construction. The derived `Default` initializes all provider groups to their default function tables.

## Dependencies
The struct depends on `crate::queries` and `crate::hooks` provider types. The module tree depends on `util::bug` for compiler bug reporting support.

## Integration points
This struct is an aggregation point for rustc_middle provider registration. Compiler drivers and crates that assemble provider tables can pass a single utility-level provider bundle around rather than separate query, extern-query, and hook tables.

## Risks
Because this file is tiny, the main risk is provider table drift: adding a new provider group elsewhere requires this aggregate to be kept in sync if callers expect a complete bundle. Since the struct is `Copy`, fields should remain lightweight provider tables rather than heavyweight state.

## Test/build signals
Build errors are the main signal for provider shape mismatch. Query provider registration tests and compiler-driver integration tests may also expose omissions if a hook or query provider is not carried through this aggregate.
