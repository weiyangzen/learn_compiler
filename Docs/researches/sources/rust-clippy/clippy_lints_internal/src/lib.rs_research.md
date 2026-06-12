# Research: sources/rust-clippy/clippy_lints_internal/src/lib.rs

## Purpose

This is the crate root for Clippy's internal lints. It enables rustc private APIs, declares modules, collects all internal lint definitions, and registers their early and late lint passes with rustc's `LintStore`.

## Important APIs/Data Structures

`LINTS` is the central slice of `&Lint` references exposed to the lint store. `register_lints` is the public entry point and registers both lint metadata and lint pass constructors. The crate-level lint attributes enforce rustc and Clippy coding expectations while allowing missing internal docs and missing Clippy version attributes for this crate.

## Control Flow

At registration time, `register_lints` first calls `store.register_lints(LINTS)`. It then installs early passes for source-level AST checks and late passes for HIR/type-aware checks. Constructors mostly create unit structs, with default constructors used for stateful passes such as `Symbols` and `LintWithoutLintPass`.

## Dependencies

The crate imports numerous `rustc_private` crates: AST, HIR, lint, session, middle, errors, spans, and attribute parsing. It also depends on sibling modules in `clippy_lints_internal`, including modules beyond this work item via module declarations and lint registration.

## Integration Points

Rustc/Clippy driver code calls `register_lints`. Every listed internal lint module integrates here through `mod` declarations, entries in `LINTS`, and pass registration. The ordering matters only insofar as pass execution and duplicate lint registration are visible to rustc.

## Risks

Adding a lint but forgetting either `LINTS` or pass registration can make it unavailable or inert. Removing modules without updating this root causes build failures. Because this crate uses unstable rustc internals, upstream rustc API churn is a common breakage source.

## Test/Build Signals

The strongest signal is building the internal lints crate with the same toolchain as rustc/Clippy. UI tests for each registered lint confirm that metadata registration, pass registration, and emitted diagnostics all connect correctly.
