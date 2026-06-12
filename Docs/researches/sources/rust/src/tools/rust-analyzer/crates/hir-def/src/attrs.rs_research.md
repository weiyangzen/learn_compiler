# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/attrs.rs

## Purpose

This file implements compact, cfg-aware attribute extraction for rust-analyzer HIR definitions. Its central design is to first summarize common attributes into `AttrFlags`, then only run heavier Salsa queries for owners whose flags prove the attribute payload may exist. It covers module, item, field, and generic-parameter attributes, while delegating doc comment extraction to `attrs/docs.rs`.

## Important APIs/Data Structures

- `AttrFlags` is a `u64` bitflag set for attributes such as `#[lang]`, `#[repr]`, `#[doc(hidden)]`, `#[cfg]`, `#[test]`, `#[must_use]`, `#[rustc_*]`, and rust-analyzer internal attributes.
- `AttrFlags::query`, `query_field`, `query_generic_params`, `query_lifetime_param`, and `query_type_or_const_param` are the main entry points for compact attribute classification.
- Payload APIs include `lang_item`, `repr`, `repr_assume_has`, `legacy_const_generic_indices`, `doc_html_root_url`, `target_features`, `rustc_layout_scalar_valid_range`, `doc_aliases`, `cfgs`, `doc_keyword`, `docs`, `field_docs`, `derive_info`, `unstable_feature`, and `must_use_message`.
- `RustcLayoutScalarValidRange` records optional scalar valid range endpoints.
- `DeriveInfo` records a proc-macro or builtin derive trait name plus helper attributes.
- Internal helpers include `attrs_source`, `collect_attrs`, `collect_field_attrs`, `match_attr_flags`, `parse_repr_tt`, `merge_repr`, `parse_extra_crate_attrs`, and the local `DocAtom` parser.

## Control Flow

Attribute collection starts by locating syntax with `attrs_source`, which handles crate roots, file modules, inline modules, block modules, and all `AttrDefId` item variants. `collect_attrs` chains extra crate attributes, outer module declaration attributes, and the owner's own inner/outer attributes, then runs `expand_cfg_attr` so `cfg_attr` is interpreted against crate cfg options. `match_attr_flags` inspects each `ast::Meta` variant and sets bits without preserving full syntax.

Field and generic-parameter paths are specialized. `collect_field_attrs` walks record or tuple fields for a `VariantId`, skips cfg-disabled fields, and stores per-field results in `ArenaMap<LocalFieldId, T>`. `query_generic_params` avoids creating a query for definitions without non-self parameters, then separately scans lifetime and type/const parameter child sources.

Payload methods follow a repeated lazy pattern: check `AttrFlags`, return an empty/default value when absent, and otherwise enter a tracked query that reparses the relevant attribute payload. Examples include parsing `#[repr(...)]` into `ReprOptions`, collecting `#[target_feature(enable = "...")]` values into an `FxHashSet<Symbol>`, combining multiple `#[cfg]` attributes into `CfgExpr::All`, and parsing `#[doc(alias = "...")]` or `#[doc(alias(...))]`.

## Dependencies

The file depends heavily on `syntax::ast` attribute APIs, `hir_expand::attrs::{expand_cfg_attr, AstPathExt, AstKeyValueMetaExt}`, `base_db::Crate`, `cfg::{CfgExpr, CfgOptions}`, Salsa tracked queries, `la_arena::ArenaMap`, interned `Symbol`s, and `rustc_abi::ReprOptions`. It also integrates with crate-local IDs, resolvers, module origins, generics child sources, and `attrs::docs`.

## Integration Points

- `db.rs` uses `AttrFlags::query` to implement `crate_supports_no_std`.
- Name resolution, lang item collection, completion logic, diagnostics, macro handling, type layout, target-feature analysis, derive handling, and documentation rendering consume these flags and payload queries.
- `AttrFlags::docs` and `field_docs` call into `attrs/docs.rs` with the right resolver, cfg options, and inner-attribute node.
- `parse_repr_tt` depends on `builtin_type.rs` for integer repr suffix handling.
- `attrs_source` is a crossroad between definition IDs and source syntax from item/module lookup infrastructure.

## Risks

- Many attributes are detected textually rather than semantically; the file itself notes this for `IS_TEST` and `IS_BENCH`.
- Adding a new payload query without a corresponding flag check can increase Salsa memory use across many items.
- `collect_field_attrs` increments local field indexes only for cfg-enabled fields, so changes to cfg filtering can affect field-id alignment.
- `parse_extra_crate_attrs` concatenates raw crate attribute strings and reports parse errors by offset; malformed synthetic attrs can hide all extra attrs for a crate.
- `parse_repr_tt` is permissive and defaults invalid `packed(...)` input to `Align::ONE`, so consumers must not treat it as full rustc validation.
- `DocAtom` is a small parser for the subset of doc attribute syntax needed here; new rustdoc forms may require updates in both flag extraction and payload extraction.

## Test/Build Signals

This file contains a focused `crate_attrs` test using `TestDB::with_single_file` to verify fixture crate attrs such as `no_std` and `cfg(...)` are visible on the root module. Additional validation is mostly indirect through rust-analyzer query, lowering, documentation, and HIR tests that call the public `AttrFlags` APIs.
