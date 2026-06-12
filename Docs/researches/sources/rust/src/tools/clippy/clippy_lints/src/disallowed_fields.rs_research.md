# Research: sources/rust/src/tools/clippy/clippy_lints/src/disallowed_fields.rs

## Purpose
This module implements `DISALLOWED_FIELDS`, a configuration-driven style lint that warns on use of field definitions listed in `clippy.toml`.

## Important APIs/Data Structures
`DisallowedFields` stores `disallowed: DefIdMap<(&'static str, &'static DisallowedPath)>`, built by `create_disallowed_map` from `conf.disallowed_fields` in field namespace.

## Control Flow
`check_expr` catches path expressions resolving directly to fields and field-access expressions by deriving the parent type and field name. `check_pat` catches struct and variant pattern fields by resolving the ADT/variant and comparing field identifiers to field definitions. Matching `DefId`s emit diagnostics with optional config-provided amendments.

## Dependencies
It depends on Clippy configuration types, path namespace resolution, field `DefId` lookup by name, rustc HIR expression/pattern matching, ADT metadata, and diagnostics.

## Integration Points
The lint is inactive unless users configure disallowed fields. It shares `DisallowedPath` behavior with disallowed methods, macros, and types, including reasons and amendments.

## Risks
Field access requires reconstructing the field `DefId` from adjusted parent type and identifier, which can fail for unusual types or unresolved cases. Pattern matching must handle structs and enum variants separately.

## Test/Build Signals
Tests should include field reads, struct literals or paths where applicable, struct patterns, enum variant patterns, configured reasons, invalid config handling through the shared mapper, and unconfigured no-op behavior.
