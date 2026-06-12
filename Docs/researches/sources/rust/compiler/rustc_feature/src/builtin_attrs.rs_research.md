# Research: sources/rust/compiler/rustc_feature/src/builtin_attrs.rs

## Purpose
This file defines rustc's built-in attributes and gated `cfg` keys. It records which attributes are stable, unstable, internal, or feature-gated, and provides attribute input templates used to produce suggestions for malformed or unknown attributes.

## Important APIs and Data Structures
`GatedCfg` is `(cfg_name, feature_symbol, GateFn)` and `GATED_CFGS` lists cfg keys guarded by feature gates. `AttributeGate` distinguishes `Ungated` from `Gated { feature, message, check, notes }`. `AttributeTemplate` records allowed top-level forms: word, list, one-of, name-value string, and docs link. `AttrSuggestionStyle` controls whether suggestions look like normal attributes, embedded attributes, or macro calls. `BuiltinAttribute` stores an attribute name and gate. `BUILTIN_ATTRIBUTES` is the authoritative static table, and `BUILTIN_ATTRIBUTE_MAP` lazily builds a duplicate-checked lookup map.

## Control Flow
`find_gated_cfg` scans `GATED_CFGS` by cfg symbol predicate. `AttributeTemplate::suggestions` builds possible spellings for an attribute, applying inner/outer/macro/embedded syntax and optional `unsafe(...)` wrapping, then sorts suggestions. Macros such as `ungated!`, `gated!`, `rustc_attr!`, `experimental!`, and `template!` compress the large static declarations. `BUILTIN_ATTRIBUTE_MAP` initializes on first use and panics on duplicate attribute names.

## Dependencies
The file depends on `std::sync::LazyLock`, `rustc_data_structures::fx::FxHashMap`, `rustc_ast::ast::Safety`, `rustc_hir::AttrStyle`, `rustc_span::{Symbol, sym}`, and the local `Features` type whose generated methods serve as gate predicates.

## Integration Points
The parser, attribute validator, feature-gate visitor, diagnostics, rustdoc, and internal compiler passes use these definitions to decide whether an attribute is known and gated. The exported `find_gated_cfg`, `is_builtin_attr_name`, `BUILTIN_ATTRIBUTES`, and `BUILTIN_ATTRIBUTE_MAP` are re-exported by `lib.rs`.

## Risks
The built-in attribute table is policy-heavy and easy to desynchronize from parser behavior, feature names, or rustdoc/stability handling. Duplicate names panic lazily at runtime. Incorrect gate functions can allow unstable attributes on stable builds or reject valid internal compiler usage. Suggestion templates only model top-level shape, so they must not be treated as full syntax validation.

## Test/Build Signals
Signals include attribute-gate UI tests, tidy checks for feature and symbol consistency, compiler tests using rustc internal attributes, cfg-gate tests, and unit or UI coverage for suggestions involving inner, outer, embedded, macro, and unsafe attribute syntax.
