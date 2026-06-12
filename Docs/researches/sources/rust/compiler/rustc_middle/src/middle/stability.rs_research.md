# Research: sources/rust/compiler/rustc_middle/src/middle/stability.rs

## Purpose
This file implements stability and deprecation checking helpers for cross-crate API use, including diagnostics for unstable features, deprecated items, default-body stability, and const-stability syntax.

## Important APIs/Data Structures
`StabilityLevel` distinguishes stable and unstable items. `UnstableKind` distinguishes regular from const-stability errors. `DeprecationEntry` records deprecation metadata and optional local origin. `DeprecationSuggestion`, `Deprecated`, and `deprecated_since_kind` build deprecation diagnostics. `EvalResult` reports stability evaluation as `Allow`, `Deny`, or `Unmarked`. `AllowUnstable` lets selected callers bypass unstable denial while still reporting deprecation.

## Control Flow
`report_unstable` emits feature-gate diagnostics. `early_report_macro_deprecation` buffers macro deprecation lints unless inside derive expansion. `late_report_deprecation` skips derive expansion and allowed deprecation lints, then emits node-span lint diagnostics with optional suggestions. `eval_stability_allow_unstable` first reports deprecation, skips unstable checks for non-staged APIs and local items, then evaluates stability metadata, span allowances, enabled features, `implied_by`, `rustc_private` force behavior, and explicit allowance. `check_optional_stability` converts `EvalResult` to diagnostics or custom unmarked handling. `eval_default_body_stability` and `check_const_stability` apply related logic to default bodies and const trait syntax.

## Dependencies
The module depends on HIR stability/deprecation attributes, feature gates, session diagnostics, lints, spans, symbols, `TyCtxt` stability lookup queries, and pretty-printing without trimmed paths.

## Integration Points
Name resolution, type checking, method lookup, const trait syntax checking, macro expansion deprecation paths, and lint emission all use this stability layer. It integrates with crate metadata through `lookup_stability`, `lookup_deprecation_entry`, `lookup_default_body_stability`, and `lookup_const_stability`.

## Risks
Cross-crate and local-item distinctions are central; enforcing local unstable items would break staged API crates, while failing to enforce cross-crate items exposes unstable APIs. Deprecation origin suppression avoids duplicate field/member lints but staged API rustc-version deprecations intentionally recurse. Feature `implied_by` and allocator API suggestions are special cases that can regress diagnostics.

## Test/Build Signals
Feature-gate UI tests, deprecation lint tests, staged API tests, rustc_private tests, default body stability tests, const trait stability tests, macro deprecation tests, and allocator API suggestion tests validate behavior. Diagnostic derive compilation checks message/subdiagnostic wiring.
