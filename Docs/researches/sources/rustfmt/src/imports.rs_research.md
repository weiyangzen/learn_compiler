# Research: sources/rustfmt/src/imports.rs

## Purpose

This file handles formatting, sorting, flattening, normalizing, and merging Rust `use` declarations. It translates rustc AST import trees into rustfmt-specific `UseTree` and `UseSegment` structures so imports can be compared, deduplicated, regrouped by configured granularity, and rewritten with comments preserved.

## Important APIs and Data Structures

- `path_to_imported_ident` returns the imported identifier from an AST path.
- `FmtVisitor::format_import` formats a top-level use item and updates visitor state.
- `UseSegmentKind` represents identifier, `self`, `super`, `crate`, glob, and nested-list segments, each with optional aliases where applicable.
- `UseSegment` stores a segment kind plus style edition for ordering behavior.
- `UseTree` stores a path of segments, source span, optional nested-list comment data, and top-level visibility/attributes.
- `normalize_use_trees_with_granularity` flattens and merges imports according to `ImportGranularity`.
- `SharedPrefix` models crate-level, module-level, or any shared-prefix merging.

## Control Flow

Top-level import formatting starts in `FmtVisitor::format_import`, which builds a `UseTree` from the AST, rewrites it as a top-level `use ...;`, and either replaces the original text, removes empty normalized imports, or preserves the original snippet on failure.

`UseTree::from_ast` walks the AST prefix and use-tree kind, handles leading global paths, extracts nested-list comments through `itemize_list`, tracks aliases, and builds rustfmt's internal representation. `normalize` removes empty imports, simplifies `foo::self`, converts aliased `self`, collapses one-item lists when safe, recursively normalizes nested lists, sorts, and deduplicates.

Granularity normalization flattens trees as needed, sorts them, and merges compatible imports by shared prefix. `merge_use_trees_inner` picks an existing tree to merge with based on the configured prefix strategy, while `merge_rest` builds nested-list structures for the differing suffixes. Rewriting walks path segments, inserts `::`, and delegates nested lists to list formatting.

## Dependencies

The module depends on `rustc_ast`, `rustc_span`, `itertools`, `core::hash`, internal comment handling, config options for import granularity/layout/indent and editions, list formatting utilities, rewrite traits, `Shape`, version sorting, span utilities, `Spanned`, visibility comparison, identifier rewriting, and `FmtVisitor`.

## Integration Points

This is the import subsystem used by visitor item formatting and any code that sorts or groups `use` declarations. It integrates with config values such as `imports_granularity`, `imports_layout`, `imports_indent`, `trailing_comma`, `inline_attribute_width`, edition, and style edition. It also interacts with comment preservation through `ListItem` and `combine_strs_with_missing_comments`.

## Risks

Import rewriting is idempotence-sensitive: sorting, alias comparison, raw identifier handling, style-edition differences, and deduplication must agree with emitted text. Comments and attributes disable or constrain several normalization/merge paths, so changes can accidentally move comments or lose attributes. The module explicitly notes repeated allocation and duplicated stringification work. Special cases for global paths, `self`, aliases, and `ImportGranularity::Module` can produce subtle regressions.

## Test and Build Signals

The file has an extensive local test module with a small parser for test-only `UseTree` values and tests covering normalization, merging, flattening, ordering, and granularity behavior. Broader signals come from rustfmt import-formatting regression tests. Build compatibility depends on `rustc_ast::UseTreeKind`, visibility structures, and edition/style-edition config APIs.
