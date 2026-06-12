# Research: sources/rust/compiler/rustc_middle/src/ty/error.rs

## Purpose

This file contains type-error wording and type string shortening utilities. It adapts `rustc_type_ir::error::TypeError` to human-readable diagnostic text, describes type categories for mismatch messages, and provides `TyCtxt` helpers for bounded-length rendering and optional long-type output files.

## Important APIs and Data Structures

- `pub use rustc_type_ir::error::ExpectedFound` reexports the expected/found pair type.
- `pub type TypeError<'tcx>` aliases the type-ir `TypeError<TyCtxt<'tcx>>`.
- `TypeErrorToStringExt::to_string` maps type errors to concise diagnostic messages.
- `Ty::sort_string` describes a type in mismatch messages, often as a category such as `closure`, `fn pointer`, `future`, or `associated type`.
- `Ty::prefix_string` returns a noun phrase for labels such as `array`, `mutable reference`, or `type parameter`.
- `TyCtxt::string_with_limit` renders a value with path trimming until it fits a requested length.
- `TyCtxt::short_string` and `short_string_namespace` render values for diagnostics, optionally writing long forms to a temp file.

## Control Flow

`TypeError::to_string` pattern-matches every concrete error variant. Simple variants map to static text. Mismatch-like variants format expected/found values using `sort_string`, trait paths, projection names, const values, or ABI/safety/polarity details. The local helper `report_maybe_different` avoids unhelpful wording such as "expected closure, found closure" by noting that the found value is a different instance of the same category.

`Ty::sort_string` pattern-matches on `TyKind`. It prefers semantic categories for function items, trait objects, closures, coroutines, inference variables, aliases, params, opaques, and errors. For fallback types, it uses `TyCtxt::string_with_limit` with a limit derived from diagnostic width.

`short_string_namespace` first renders the full value. If long-type output is disabled, verbose mode is enabled, or the rendered string is short enough, it returns the full string. Otherwise it computes a shortened string, creates or reuses a diagnostic temp file keyed by a hash of the value, appends the full type only once, and returns the short string.

## Dependencies

The file depends on:

- `rustc_type_ir::error` for type error definitions.
- `rustc_hir` and `DefKind` for namespaces and item category checks.
- `rustc_errors::pluralize` and `rustc_hir::limit::Limit` for wording and print limits.
- `crate::ty::print::{FmtPrinter, Print, with_forced_trimmed_paths}` for rendering and path trimming.
- Standard filesystem and hashing APIs for long-type file output.

## Integration Points

Diagnostic code calls `TypeError::to_string`, `Ty::sort_string`, and `Ty::prefix_string` when producing type mismatch errors. `diagnostics.rs` uses `TyCtxt::short_string` for `IntoDiagArg` rendering of types and instances. The output-file path is coordinated through diagnostic state via a mutable `Option<PathBuf>` so the same diagnostic only notes long-type output once.

## Risks

- The wording is intentionally context-light; lifetime errors require additional notes from higher-level diagnostic code.
- `short_string_namespace` hashes the value to name temp files and appends to the file. File I/O failures silently fall back to the regular rendering.
- Structural equality for already-written lines prevents duplicate file entries, but very long or unusual rendered forms still depend on line-based comparison.
- `sort_string` and `prefix_string` must stay in sync with `TyKind` variants. Missing variants can cause less helpful fallback text or non-exhaustive build failures.
- The trimmed-path loop decrements a type limit until the output fits or reaches zero; changes to pretty printing can affect diagnostic output stability.

## Test and Build Signals

Important signals are UI tests for type mismatches, trait mismatch wording, coroutine/future diagnostics, long type file emission, verbose diagnostics, and path trimming. Build errors arise when `TypeError` or `TyKind` grows new variants without matching updates.
