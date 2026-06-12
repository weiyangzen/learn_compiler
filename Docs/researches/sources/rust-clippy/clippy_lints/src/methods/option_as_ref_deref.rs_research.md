# Research: sources/rust-clippy/clippy_lints/src/methods/option_as_ref_deref.rs

## Purpose
Detects `Option::as_ref().map(Deref::deref)` and `Option::as_mut().map(DerefMut::deref_mut)` patterns that can be expressed as `as_deref()` or `as_deref_mut()`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, taking the full method-call expression, the receiver before `as_ref` or `as_mut`, the `map` argument, a mutability flag, and `Msrv`. It recognizes direct paths to `Deref`/`DerefMut` plus diagnostic aliases such as `String::as_str`, `Vec::as_slice`, and `PathBuf::as_path`.

## Control Flow
The function first verifies that the receiver type is `Option`. It then classifies the `map` argument as either a diagnostic path or a closure whose body dereferences its parameter. If the expression is a matching deref adapter and the MSRV supports option as-deref methods, it emits a replacement for the whole call.

## Dependencies
Uses `clippy_utils` for diagnostics, snippets, MSRV checks, path resolution, `peel_blocks`, and symbols. It depends on HIR expression forms and type adjustments from `rustc_hir` and `rustc_middle`.

## Integration Points
Integrated through the `OPTION_AS_REF_DEREF` lint imported from the parent module. The method dispatcher must provide the already-decoded call pieces and mutability information.

## Risks
Closure recognition depends on precise adjustment sequences and local parameter identity. New deref-like APIs need to be added to the alias list to be linted.

## Test/Build Signals
Tests should cover immutable and mutable variants, path and closure forms, alias methods, non-`Option` receivers, and MSRV gating.
