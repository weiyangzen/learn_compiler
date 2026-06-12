# Research: sources/rust-clippy/clippy_lints/src/arbitrary_source_item_ordering.rs

## Purpose
This file implements `ARBITRARY_SOURCE_ITEM_ORDERING`, a configurable restriction lint that enforces ordering rules for modules, traits, impls, enums, and structs.

## Important APIs/data structures
`ArbitrarySourceItemOrdering` caches config-driven booleans and ordering structures from `Conf`. Helper functions convert rustc item kinds into `clippy_config` ordering enums and compute item names for sorting. It emits diagnostics via `span_lint_and_note`.

## Control flow
`check_item` skips `#[repr]` items, then checks enum variants, struct fields, trait associated items, and impl items against alphabetical or configured associated-item ordering. `check_mod` iterates module item IDs in source order, skips tests, generated items, auto-included `std`, and unnamed items, then validates module grouping order and optional alphabetical ordering within groups.

## Dependencies
It depends on HIR item structures, rustc associated-item metadata, Clippy config type definitions, and `is_cfg_test`.

## Integration points
The lint is a late pass configured by `source_item_ordering`, trait associated item ordering, and module grouping config.

## Risks
Ordering is source-order sensitive and skips several generated or ambiguous cases. Trait impl names are synthesized from paths and may not cover type-relative paths.

## Test/build signals
UI tests should cover each enabled category, grouping configs, repr exclusions, cfg-test exclusions, and macro/generated code behavior.
