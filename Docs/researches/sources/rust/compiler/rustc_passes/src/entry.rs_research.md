# Research: sources/rust/compiler/rustc_passes/src/entry.rs

## Purpose
This file computes the crate entry function for executable outputs. It honors `#![no_main]`, `#[rustc_main]`, resolved `crate::main`, and `-Zon-broken-pipe` sigpipe configuration while producing helpful diagnostics for missing or invalid mains.

## Important APIs/data structures
`EntryContext` stores the `TyCtxt`, the first `#[rustc_main]` function found, and spans for non-root functions named `main`. `entry_fn` is the provider implementation. `check_and_search_item` classifies free HIR items using `rustc_ast::entry::entry_point_type`. `configure_main`, `sigpipe`, and `no_main_err` finalize the result or diagnostic.

## Control flow
`entry_fn` first exits for non-executable crate types and for `#![no_main]`. It scans `tcx.hir_free_items()` and records root or non-root entry candidates. If a `#[rustc_main]` function exists, it wins. Otherwise `configure_main` uses resolver output `tcx.resolutions(()).main_def` and validates that a local resolved main is not a foreign item. When no usable function exists, `no_main_err` builds E0601 with the crate name, filename if available, non-root `main` hints, empty-file handling, and optional teach note.

## Dependencies
The file depends on HIR item iteration, resolver main resolution, crate type configuration, session source maps, `EntryFnType`, and diagnostics in `errors.rs`.

## Integration points
`provide` installs `entry_fn`. The dead-code pass seeds from `tcx.entry_fn(())`, and later compiler phases use the selected `(DefId, EntryFnType)` for executable startup generation.

## Risks
Entry discovery is split between HIR scanning and resolver results, so changes to resolver `main_def` semantics must stay aligned. Diagnostics depend on accurate root-parent checks and filename remapping. Multiple `#[rustc_main]` attributes emit errors but the first one still determines context.

## Test/build signals
UI tests should cover normal `fn main`, missing main, nested `main`, `extern` main, `#![no_main]`, multiple `#[rustc_main]`, non-function `crate::main`, and all `on_broken_pipe` settings. Build signal is successful provider installation for executable and non-executable crate types.
