# Research: sources/rust-clippy/clippy_lints/src/disallowed_fields.rs

## Purpose
Implements configurable `DISALLOWED_FIELDS`, warning on field reads, field paths, and field patterns configured in `clippy.toml`.

## Important APIs/Data Structures
`DisallowedFields` stores a `DefIdMap<(&'static str, &'static DisallowedPath)>`. `new` builds it with `create_disallowed_map(..., PathNS::Field, DefKind::Field, ...)`. Field expression lookup uses `get_field_def_id_by_name`.

## Control Flow
`check_expr` handles direct field paths and `ExprKind::Field` accesses. For field access syntax, it resolves the parent type, finds the field by name, and looks up the field `DefId` in the configured map. `check_pat` handles struct and enum-variant destructuring by resolving the pattern path, walking declared pattern fields, and matching each against ADT or variant field definitions.

## Dependencies
Depends on `clippy_config::Conf`, `DisallowedPath`, `create_disallowed_map`, `clippy_utils::ty`, HIR expression/pattern APIs, and rustc type checking.

## Integration Points
The pass is constructed with global Clippy config and a `TyCtxt`; diagnostics use `DisallowedPath::diag_amendment` to add reason/replacement metadata from configuration.

## Risks
Field lookup by name can miss cases where type information is unavailable. Pattern handling must distinguish struct definitions from enum variants or it can report the wrong field.

## Test/Build Signals
Tests should use configured fields for expression access, associated field paths, struct patterns, enum variant patterns, reasons, replacements, and invalid or unconfigured fields.
