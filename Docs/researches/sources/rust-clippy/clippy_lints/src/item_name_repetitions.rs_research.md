# Research: sources/rust-clippy/clippy_lints/src/item_name_repetitions.rs

## Purpose
`item_name_repetitions.rs` implements four naming lints: `ENUM_VARIANT_NAMES`, `MODULE_INCEPTION`, `MODULE_NAME_REPETITIONS`, and `STRUCT_FIELD_NAMES`. Together they detect repeated enum, module, item, and struct-field naming patterns that reduce clarity or create redundant paths.

## Important APIs/data structures
`ItemNameRepetitions` stores a stack of `ModInfo` entries plus thresholds and naming config from `Conf`. `ModInfo` tracks module name, camel-case form, public visibility, and whether traversal is inside a body. Helpers use string utilities such as `camel_case_split`, `to_camel_case`, `to_snake_case`, `count_match_start`, and `count_match_end`.

## Control flow
`check_item` handles module inception, enum variant checks, struct field checks, public item/module repetition, and module stack push. `check_item_post` pops modules. `check_body` and `check_body_post` update `in_body_count` so items inside function bodies do not participate in module-level naming lints. Enum checks compare individual variants against the enum name and detect common affixes across all variants. Struct checks detect common field affixes and fields that start or end with the struct name, while respecting thresholds and export-breaking config.

## Dependencies
The lint depends on HIR item/variant/field data, effective visibility, proc-macro detection, string utilities, boolean-field detection, and diagnostic helpers.

## Integration points
`lib.rs` registers `ItemNameRepetitions::new(conf)` as a late pass. It uses many naming-related configuration options, including thresholds, allowed prefixes, exact repetition allowance, private module inception allowance, and exported API avoidance.

## Risks
Naming heuristics are inherently style-sensitive and can produce false positives for domain vocabulary. Unicode and non-casing characters are documented limitations. Public API avoidance and macro hygiene checks reduce churn but can also suppress useful diagnostics.

## Test/build signals
Tests should cover enum prefix/suffix/common-affix cases, tuple variant path exceptions, module inception, public module item repetition, allowed prefixes, struct common affixes, boolean field suppression, exported API config, body nesting, and proc-macro/external macro filters.
