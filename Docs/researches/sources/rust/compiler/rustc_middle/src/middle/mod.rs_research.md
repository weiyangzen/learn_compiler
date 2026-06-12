# Research: sources/rust/compiler/rustc_middle/src/middle/mod.rs

## Purpose
This module file publishes the `middle` layer submodules and defines the nested `lib_features` data model for library feature stability.

## Important APIs/Data Structures
It reexports submodules including `codegen_fn_attrs`, `dead_code`, `debugger_visualizer`, `deduced_param_attrs`, `dependency_format`, `exported_symbols`, `lang_items`, `privacy`, `region`, `resolve_bound_vars`, and `stability`. Nested `lib_features` defines `FeatureStability` with `AcceptedSince(Symbol)` and `Unstable { old_name: Option<Symbol> }`, plus `LibFeatures`, which stores feature stability and spans in an `UnordMap`.

## Control Flow
The only runtime logic is `LibFeatures::to_sorted_vec`, which converts unordered feature data to stable order with `to_sorted_stable_ord`, then drops spans and returns `(Symbol, FeatureStability)` pairs.

## Dependencies
The module depends on each listed sibling module. `lib_features` depends on `UnordMap`, rustc blob decoding/encoding/stable hashing, and `rustc_span::{Span, Symbol}`.

## Integration Points
`rustc_middle::middle` becomes the public namespace for mid-level compiler metadata. `LibFeatures` integrates with stability and feature-gating machinery by tracking accepted and unstable library features collected from attributes.

## Risks
Omitting a submodule declaration makes its source unreachable from the crate root. `LibFeatures` deliberately uses an unordered map, so consumers needing deterministic output must go through `to_sorted_vec`. Stability data must retain spans internally for diagnostics while exposing sorted span-free summaries.

## Test/Build Signals
Compilation validates module paths. Feature-gate and stability tests that inspect sorted library features validate `to_sorted_vec`. Stable hashing and blob decoding derives are build signals for query persistence and metadata use.
