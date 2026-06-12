# Research: sources/rust/compiler/rustc_feature/src/unstable.rs

## Purpose
This file declares active unstable language features and implements the `Features` data structure used by later compiler passes to query enabled feature gates. It also records feature usage for incremental compilation and optional metrics output.

## Important APIs and Data Structures
`TRACK_FEATURE` is an `AtomicRef<fn(Symbol)>` hook used to record feature usage. `FeatureStatus` classifies declared gates as default unstable, incomplete, or internal. `Features` stores enabled language features, enabled library features, and a combined `FxHashSet<Symbol>`. `EnabledLangFeature` records gate name, attribute span, and optional stable-since symbol; `EnabledLibFeature` records gate name and span. The `declare_features!` macro emits `UNSTABLE_LANG_FEATURES`, one query method per feature, and `incomplete` and `internal` classifiers.

## Control Flow
Feature collection code calls `set_enabled_lang_feature` or `set_enabled_lib_feature`, which push detailed records and insert the symbol into the combined set. Feature queries call generated methods such as `features().coroutines()` or the generic `enabled(symbol)`, which invokes `TRACK_FEATURE` when a feature is present. The generated `incomplete` and `internal` methods classify known language features and treat enabled library features ending in `_internal` or `_internals`, plus `core_intrinsics`, as internal.

`dump_feature_usage_metrics` writes JSON with timestamps for enabled library and language features. The bottom of the file also declares `INCOMPATIBLE_FEATURES` and `DEPENDENT_FEATURES` for feature combinations that must error or imply prerequisite checks.

## Dependencies
The file depends on `std::path::PathBuf`, `std::time`, `rustc_data_structures::{AtomicRef, fx::FxHashSet, stable_hash::*}`, `rustc_span::{Span, Symbol, sym}`, `serde` serialization, and the shared `Feature` and `to_nonzero` helpers.

## Integration Points
Compiler feature parsing populates `Features`; later passes query generated methods for gated syntax, semantics, cfg keys, and attributes. Incremental compilation integrates through `TRACK_FEATURE` and stable hashing of enabled feature lists. Metrics output integrates with build or telemetry tooling that requests a JSON file. The source is also parsed by tidy and referenced by the unstable book workflow.

## Risks
The macro-generated method set is a wide compiler API, so renaming or moving features breaks downstream checks. `incomplete` and `internal` panic for unknown disabled symbols, requiring callers to ask about declared features only. Stable hashing deliberately skips the combined set, so list ordering and contents must remain deterministic. The metrics writer creates files directly and can fail on filesystem errors.

## Test/Build Signals
Signals include tidy feature-list checks, unstable feature-gate UI tests, incomplete/internal feature warnings, bootstrap builds, incremental compilation tests that replay feature usage, metrics-output tests where configured, and compile errors whenever feature symbols or generated query methods drift.
