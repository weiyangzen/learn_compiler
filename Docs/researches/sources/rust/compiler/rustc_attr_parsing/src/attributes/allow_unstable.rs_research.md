# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/allow_unstable.rs

## Purpose
This file parses attributes that allow or bind unstable feature use: `allow_internal_unstable`, `unstable_feature_bound`, and `rustc_allow_const_fn_unstable`.

## Important APIs and Data Structures
`AllowInternalUnstableParser`, `UnstableFeatureBoundParser`, and `RustcAllowConstFnUnstableParser` implement `CombineAttributeParser`. Their outputs are `AttributeKind::AllowInternalUnstable`, `AttributeKind::UnstableFeatureBound`, and `AttributeKind::RustcAllowConstFnUnstable`. `parse_unstable` extracts a list of feature-name symbols from meta-item word arguments.

## Control Flow
Each parser's `extend` calls `parse_unstable`. The unstable-feature-bound parser first checks `features().staged_api()` and emits `StabilityOutsideStd` when used outside staged API mode. `parse_unstable` requires list syntax, emits `ExpectsFeatureList` for non-lists, iterates mixed list parameters, accepts word meta-items, and emits `ExpectsFeatures` for literals or malformed entries.

## Dependencies
The file uses the attribute parser prelude for parser traits, symbols, spans, targets, templates, and `AttributeKind`. Diagnostics come from `crate::session_diagnostics`. It also uses `std::iter` to pair parsed features with attribute spans.

## Integration Points
The parsers feed the common attribute aggregation pipeline via `CombineAttributeParser`. Target restrictions distinguish macro/function/internal uses from trait and const-fn-specific unstable allowances. Parsed features later inform stability and const-evaluation checks.

## Risks
Feature names are accepted syntactically as symbols here; semantic validity is deferred. Mis-targeted attributes can become warnings or errors depending on `AllowedTargets`. The staged API check is specific to `unstable_feature_bound`, so moving that policy elsewhere could duplicate or lose diagnostics.

## Test/Build Signals
Useful tests should cover word versus list syntax, malformed list entries, duplicate/combined attributes, use outside staged API mode, and target validation on functions, macros, traits, impls, fields, and arms.
