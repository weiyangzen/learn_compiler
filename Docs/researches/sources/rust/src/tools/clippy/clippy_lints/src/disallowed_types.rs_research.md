# Research: sources/rust/src/tools/clippy/clippy_lints/src/disallowed_types.rs

## Purpose
This module implements `DISALLOWED_TYPES`, a configuration-driven style lint that warns on configured nominal or primitive type uses.

## Important APIs/Data Structures
`DisallowedTypes` stores `def_ids` for nominal type definitions and `prim_tys` for primitive types. `def_kind_predicate` defines accepted configured targets: structs, unions, enums, traits, aliases, foreign types, and associated types.

## Control Flow
`new` builds the maps from `conf.disallowed_types` in type namespace. `check_res_emit` matches a resolved type `Res` against nominal or primitive maps and emits with config amendments. Callbacks check single `use` items, type paths, and trait references.

## Dependencies
The lint depends on Clippy config mapping, rustc HIR item/type/trait-ref resolution, primitive type representation, `DefKind`, and diagnostics.

## Integration Points
It is inactive without configuration and shares `DisallowedPath` behavior with the other disallowed-path lints. It catches both imports and actual type mentions so disallowed APIs can be discouraged at module boundaries and use sites.

## Risks
Glob imports and value-level constructor uses are outside this module's direct callback coverage unless they produce a checked type path elsewhere. Type aliases and associated types can create indirect usage questions that depend on resolution behavior.

## Test/Build Signals
Tests should cover direct type annotations, trait bounds, `use` imports, primitive types, aliases, associated types, configured reasons/replacements, invalid config with `allow-invalid`, and allowed unconfigured types.
