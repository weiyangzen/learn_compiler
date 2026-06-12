# Research: sources/rust/compiler/rustc_attr_parsing/src/target_checking.rs

## Purpose
This file checks whether parsed attributes are applied to legal HIR targets and formats diagnostics for invalid or deprecated placements. It also handles special crate-level and where-clause attribute restrictions.

## Important APIs/Data Structures
- `AllowedTargets` represents strict allow lists or allow lists with warnings for the rest.
- `Policy` distinguishes allowed, silently allowed, warned, and hard-error targets.
- `AllowedResult` is the check result used by diagnostics.
- `AttributeParser::check_target`, `check_crate_level`, `check_invalid_crate_level_attr_item`, and `check_invalid_where_predicate_attrs` implement placement checks.
- `ALL_TARGETS` enumerates every target usable by catch-all or not-yet-ported attributes.

## Control Flow
`check_target` special-cases crate-only attributes and crate-level `repr`, then maps target policy to allowed, lint warning, or hard error. Warning/error diagnostics use `allowed_targets_applied` to filter feature-gated targets and collapse related groups like functions, methods, impl blocks, and data types. Crate-level invalid built-ins attempt to replace a stashed macro-resolution error with a more specific attribute error. Where predicates reject all attributes except cfg/cfg_attr-derived allowed cases.

## Dependencies
The file depends on HIR targets and attributes, feature flags, rustc lint diagnostics, source-map snippets, span manipulation, and diagnostic types from both `errors.rs` and `session_diagnostics.rs`.

## Integration Points
`interface.rs` calls `check_target` after a known attribute parser accepts an attribute, and later calls where-predicate validation after parsing. Attribute parser definitions provide `AllowedTargets` through the registry in `context.rs`.

## Risks
The crate-level next-item span finder is heuristic and comments note incomplete nested-comment/attribute skipping. Target grouping is diagnostic-only but can mislead if feature filtering is stale. The special handling for built-in macro resolution is temporary and tied to stashed diagnostic keys.

## Test/Build Signals
UI tests should cover invalid targets, future-compat warnings, crate-level outer-vs-inner suggestions, where-clause attributes, feature-gated targets, and crate-level built-ins such as `derive`, `test`, and `global_allocator`.
