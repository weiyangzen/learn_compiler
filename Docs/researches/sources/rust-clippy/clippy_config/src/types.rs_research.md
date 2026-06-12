# Research: sources/rust-clippy/clippy_config/src/types.rs

## Purpose
This file defines custom data types used by Clippy configuration entries, including disallowed path handling, macro brace matchers, and source item ordering rules.

## Important APIs/data structures
Key types include `Rename`, `DisallowedPath`, `DisallowedPathWithoutReplacement`, `MacroMatcher`, `MatchLintBehaviour`, `SourceItemOrdering`, `SourceItemOrderingModuleItemGroupings`, `SourceItemOrderingTraitAssocItemKinds`, `SourceItemOrderingWithinModuleItemGroupings`, `PubUnderscoreFieldsBehaviour`, and `InherentImplLintScope`. `create_disallowed_map` resolves configured paths to `DefId` and primitive-type maps.

## Control flow
Custom serde implementations validate TOML shapes: disallowed paths can be strings or tables, macro matchers require a valid opening brace, ordering configs reject duplicates or missing item kinds, and within-group ordering accepts `"all"`, `"none"`, or a list. `create_disallowed_map` resolves paths in a namespace, warns for invalid reachable paths unless allowed, and returns lookup maps for lints.

## Dependencies
It depends on `clippy_utils::paths`, rustc `TyCtxt`, `DefKind`, `PrimTy`, diagnostic APIs, rustc hash maps, serde, and standard collections.

## Integration points
`conf.rs` uses these types as field types in `Conf`. Lints use the resolved disallowed maps and ordering helpers to enforce configuration-driven behavior.

## Risks
Path resolution depends on compiler namespaces and loaded crates. Ordering validation requires every known item kind, so adding a new kind requires updating defaults and tests. Some serialize implementations are intentionally unimplemented for empty-list defaults and should not be called for non-empty values.

## Test/build signals
Signals include `clippy_config` tests, TOML UI tests for malformed configs, and lints using disallowed paths or source ordering configs.
