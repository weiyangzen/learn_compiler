# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/lib.rs

## Purpose
This is the crate root for Clippy's internal lint crate. It enables rustc-private APIs, declares module boundaries, collects all internal lint statics, and registers early and late lint passes with rustc's `LintStore`.

## Important APIs/Data Structures
The central data structure is the `LINTS: &[&Lint]` slice, which lists every exported lint from the internal modules. The public `register_lints(store: &mut LintStore)` function is the crate's integration API.

## Control Flow
`register_lints` first calls `store.register_lints(LINTS)`, then registers early passes for AST-stage checks and late passes for HIR/type-aware checks. Late passes include `CollapsibleCalls`, `Symbols`, `LintWithoutLintPass`, `UnnecessaryDefPath`, `OuterExpnDataPass`, `MsrvAttrImpl`, `AlmostStandardFormulation`, `UnusualNames`, and `RepeatedIsDiagnosticItem`.

## Dependencies
The crate imports rustc internal crates (`rustc_ast`, `rustc_hir`, `rustc_lint`, `rustc_middle`, and others). It also depends on the sibling lint modules listed with `mod`.

## Integration Points
This file is the single registration point consumed by Clippy's driver/plugin setup. Adding a new internal lint requires both a module and updates to `LINTS` and pass registration when the lint has executable behavior.

## Risks
A lint static omitted from `LINTS` will not be known to rustc, and a pass omitted from registration will never execute. Mismatches are exactly the class of issue some internal lints in this crate are designed to catch.

## Test/Build Signals
Compiler build checks validate module names, rustc-private feature use, and lint symbol availability. Internal lint tests verify that registered passes actually emit diagnostics.
