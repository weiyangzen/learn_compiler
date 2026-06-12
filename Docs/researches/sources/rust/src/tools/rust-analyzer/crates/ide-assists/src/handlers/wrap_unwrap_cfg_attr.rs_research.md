# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/wrap_unwrap_cfg_attr.rs

## Purpose

This handler implements `wrap_unwrap_cfg_attr`, a bidirectional attribute refactor. It can wrap one or more attributes in `cfg_attr(...)`, unwrap a `cfg_attr` into its inner attributes, or split a selected derive path out of `#[derive(...)]` into a separate conditional derive.

## Important APIs/Data Structures

- `wrap_unwrap_cfg_attr(acc, ctx)` is the assist entry point.
- `WrapUnwrapOption` records whether the chosen operation is wrapping a specific derive element or wrapping regular attributes.
- `attempt_get_derive` analyzes the token tree of a `derive` attribute and computes the `TextRange` for a selected derive path, including multi-token paths such as `std::fmt::Debug`.
- `wrap_derive` creates a new reduced `derive` attribute plus a new `cfg_attr(cfg, derive(...))` attribute.
- `wrap_cfg_attrs` combines one or more selected attributes into one `cfg_attr`.
- `unwrap_cfg_attr` expands a `cfg_attr` back into separate inner or outer attributes.
- `SourceChangeBuilder`, AST factory helpers, `TextRange`, `NodeOrToken`, and token-tree traversal drive the edits.

## Control Flow

The entry point first decides what the cursor or selection covers. With an empty selection, it tries to find an identifier and an enclosing attribute; identifiers inside `derive` attributes are routed through `attempt_get_derive`, while other attributes become regular wrap candidates. With a non-empty selection, it accepts a selected attribute node, a set of child attributes intersecting the trimmed selection, or an identifier inside an attribute.

For regular attributes, the handler unwraps when there is exactly one selected attribute and its meta is `CfgAttrMeta`; otherwise it wraps the selected attributes. Wrapping preserves inner-vs-outer style based on `#![...]` versus `#[...]`, combines inner metas into one `cfg_attr`, replaces the original attribute range, and adds a snippet placeholder for the new `cfg` predicate. Unwrapping collects inner metas and emits separate attributes with the original indentation. Derive wrapping reconstructs the original `derive` without the selected derive path, adds a newline, and appends a `cfg_attr` containing only the selected derive.

## Dependencies

The implementation depends on syntax token navigation, trivia skipping, `ast::Attr`, `ast::Meta`, `ast::CfgAttrMeta`, token-tree APIs, and `AstNodeEdit::indent_level`. It uses `ide_db::source_change::SourceChangeBuilder` because edits add snippet annotations as part of source changes. It does not depend on semantic type analysis.

## Integration Points

`lib.rs` registers this handler globally as `wrap_unwrap_cfg_attr::wrap_unwrap_cfg_attr`. The file includes unit tests using `crate::tests::check_assist`, and the top-level doc comment is represented by a generated doctest in `tests/generated.rs`.

## Risks

Derive-path detection is token-range-based because derive lists do not expose normal path nodes. This makes comma handling, whitespace preservation, and path token coverage fragile. Some test expectations intentionally preserve extra spaces after removing a derive element, so formatting cleanup is limited. Selection handling assumes intersecting child attributes can be collected into a contiguous replacement range; unusual mixed selections may be rejected or may wrap more than expected. Unwrapping drops the original cfg predicate by design and only preserves inner metas. Attributes with complex token trees should be tested carefully because the edit reuses meta syntax rather than semantic attribute knowledge.

## Test/Build Signals

Tests cover basic derive wrapping/unwrapping, path attributes, selected multiple attributes, key-value attributes, inner attributes, selected derive entries, derive paths, and derive entries at list boundaries. The generated doctest covers the simple `#[derive(Debug)]` to `#[cfg_attr(cfg, derive(Debug))]` flow. Useful validation commands are `cargo test -p ide-assists wrap_unwrap_cfg_attr` and the generated doctest suite. Extra coverage should focus on selections spanning comments, nested attribute token trees, derive entries with trailing commas, and no-snippet-cap output.
