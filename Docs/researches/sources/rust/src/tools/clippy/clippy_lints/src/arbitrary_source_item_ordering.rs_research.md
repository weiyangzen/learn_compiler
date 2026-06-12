# Research: sources/rust/src/tools/clippy/clippy_lints/src/arbitrary_source_item_ordering.rs

## Purpose
This file implements `ARBITRARY_SOURCE_ITEM_ORDERING`, a configurable restriction lint for enforcing item ordering within modules, enums, structs, traits, and impl blocks.

## Important APIs/Data Structures
`ArbitrarySourceItemOrdering` caches configuration flags and ordering/grouping structures from `clippy_config::types`. Helper functions convert rustc HIR item and associated-item kinds into config-layer enum values. `get_item_name` derives sortable names, including synthetic names for impls based on self type and trait path.

## Control Flow
`check_item` handles enum variants, struct fields, trait items, and impl items, comparing current and previous items by configured kind order and then alphabetically when appropriate. `check_mod` iterates module items in source order, skips tests, macro expansions, unnamed generated items, and rust's injected `std`, then enforces module grouping and optional within-group sorting. Diagnostics point at the misordered item and the item it should precede.

## Dependencies
It depends on `clippy_config`, `clippy_utils::diagnostics`, `is_cfg_test`, rustc HIR item APIs, lint context APIs, associated item kinds from `rustc_middle`, and source identifiers.

## Integration Points
The lint is registered as a late pass and is heavily driven by user configuration. It relies on rustc preserving module item order in HIR.

## Risks
Ordering policy can conflict with rustfmt or human grouping conventions. The implementation must avoid generated code and layout-sensitive `#[repr]` items. Impl name extraction skips non-path self types and may miss complex trait paths. There is duplicated `lint_member_name` emission in one impl branch that deserves attention if changing behavior.

## Test/Build Signals
Tests should cover each enabled category, configuration combinations, repr exclusions, module groupings, use-item rustfmt exemptions, generated items, impl sorting, and test-module skips.
