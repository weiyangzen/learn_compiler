# Research: sources/rust/compiler/rustc_public/src/rustc_internal/pretty.rs

## Purpose
This module provides an internal experimental pretty-printer that writes stable MIR for all local items from a `TyCtxt`.

## Important APIs/data structures
The sole public API is `write_smir_pretty<'tcx, W: io::Write>(tcx: TyCtxt<'tcx>, w: &mut W) -> io::Result<()>`.

## Control flow
The function writes two warning comment lines, then calls `rustc_internal::run` with the provided `TyCtxt`. Inside the run, it gets `crate::all_local_items()` and calls `emit_mir` on each item, collecting write results but ignoring them. It then returns `Ok(())`.

## Dependencies
It depends on `rustc_middle::ty::TyCtxt`, standard IO, and the parent module's `run` function. It also depends indirectly on crate item enumeration and MIR pretty printing.

## Integration points
This is a developer-facing integration for rustc_public/stable-MIR debugging, not a stable user output format.

## Risks
Write errors from individual `emit_mir` calls are ignored because results are collected into a vector assigned to `_`. The warning text itself says the output is highly experimental. The function requires the `rustc_internal` feature/module path.

## Test/build signals
Tests should verify the warning header is emitted and that write errors from item emission are either intentionally ignored or fixed. Integration tests can run on a small crate and inspect that local MIR bodies are appended.
