# Research: sources/rust/compiler/rustc_session/src/errors.rs

## Purpose

This file defines rustc session diagnostics and helper functions for feature gates, literal parsing errors, command-line/target incompatibilities, sanitizer constraints, file output failures, and related session-level errors.

## Important APIs/Data Structures

Feature-gate helpers include `feature_err`, `feature_err_issue`, `feature_warn`, `feature_warn_issue`, `add_feature_diagnostics`, `add_feature_diagnostics_for_issue`, and `feature_err_unstable_feature_bound`. `FeatureGateError` implements `Diagnostic` and emits E0658.

Diagnostic structs and enums are mostly macro-derived with `#[derive(Diagnostic)]` or `#[derive(Subdiagnostic)]`, including `AppleDeploymentTarget`, `SuggestUpgradeCompiler`, `FeatureDiagnosticHelp`, `CliFeatureDiagnosticHelp`, sanitizer/LTO errors, file write errors, crate-name errors, literal suffix/base/width errors, cfg lint diagnostics, and target/linker constraints.

Literal helpers include `report_lit_error` and `create_lit_error`.

## Control Flow

Feature errors cancel earlier stashed early syntax warnings for the same primary span, create a diagnostic, add issue links and feature suggestions when appropriate, and optionally suggest upgrading the compiler. Feature warnings are stashed so a later hard error can steal and cancel them.

`create_lit_error` pattern-matches `LitError`, chooses a specialized diagnostic, detects width-like suffixes, suggests lowercase base prefixes for valid uppercase-prefixed literals, and formats the maximum `u128` limit for too-large integer literals.

## Dependencies

The file depends on rustc AST token/literal errors, diagnostic infrastructure, diagnostic code definitions, feature issue lookup, diagnostic derive macros, spans/symbols, target spec types, `Session`, `ParseSess`, and the unstable syntax pre-expansion lint.

## Integration Points

Parser and feature-gating code call these helpers to construct consistent diagnostics. `config.rs` and other session modules emit several structs defined here, such as `FileWriteFail` and `UnexpectedBuiltinCfg`. Diagnostic derives connect these Rust structs to translatable diagnostic messages and labels.

## Risks

Diagnostics are user-facing and often tested exactly, so message or suggestion changes can require UI test updates. Feature warning stashing must stay aligned with later hard-error cancellation to avoid duplicate messages. Literal diagnostic heuristics must avoid producing misleading machine-applicable suggestions.

## Test/Build Signals

No local unit tests are present. Coverage is primarily through parser, feature-gate, cfg, sanitizer, and command-line UI tests. Build-time macro expansion validates diagnostic attributes and field usage.
