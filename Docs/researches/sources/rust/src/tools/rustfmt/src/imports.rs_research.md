# Research: sources/rust/src/tools/rustfmt/src/imports.rs

## Purpose

This file implements rustfmt's import formatting, sorting, normalization, flattening, and merging logic. It translates `rustc_ast` use trees into rustfmt-owned `UseTree` structures so formatting decisions can be made after applying rustfmt's normalizations rather than relying directly on compiler AST ordering.

## Important APIs/Data Structures

- `path_to_imported_ident`: returns the imported identifier from an AST path.
- `FmtVisitor::format_import`: formats a top-level `use` item and writes or preserves source text.
- `UseSegmentKind`: internal segment variants for identifiers with aliases, `self`, `super`, `crate`, globs, and nested lists.
- `UseSegment`: segment plus `StyleEdition`, used for formatting and edition-aware sorting.
- `UseTree`: path vector plus span, nested-list comment metadata, optional visibility, and optional attributes.
- `normalize_use_trees_with_granularity`: applies import granularity policy (`Item`, `Preserve`, `Crate`, `Module`, `One`).
- `flatten_use_trees`: flattens nested imports and deduplicates by first occurrence.
- `UseTree::from_ast` and `from_ast_with_normalization`: convert rustc AST use trees into the internal representation.
- `UseTree::normalize`: removes empty/self-only imports, normalizes `foo::self`, collapses sole nested lists, sorts/deduplicates list imports.
- `UseTree::flatten`, `merge`, `share_prefix`, `nest_trailing_self`: import-granularity helpers.
- `rewrite_nested_use_tree`: formats nested `{...}` lists with configured indentation, layout, and trailing comma behavior.
- `impl Rewrite for UseSegment` and `UseTree`: string rendering under `Shape`.
- `SharedPrefix`: merge policy for crate-level, module-level, or one-use merging.

## Control Flow

`FmtVisitor::format_import` converts the AST use tree using `UseTree::from_ast`, rewrites it as a top-level import, and either writes the formatted `use` item, removes it when normalization produced an empty string, or falls back to preserving the original span if rewriting fails.

AST conversion walks path prefixes, handles leading global `::` paths for Rust 2018+, captures nested-list comments with `itemize_list`, preserves visibility/attributes for top-level items, and handles aliases including underscore imports.

Normalization first removes empty imports and some self-only cases, rewrites `foo::self` to `foo`, moves `foo::self as bar` into an alias on `foo`, collapses single-item nested lists when safe, then recursively normalizes, sorts, and deduplicates nested lists.

Granularity handling either preserves imports, flattens to individual items, or repeatedly merges compatible trees. Merging is blocked by comments, attributes, differing visibility, or empty paths. `merge_rest` and `merge_use_trees_inner` build nested lists under shared prefixes and sort/dedup them.

Rewriting walks path segments, emits `::` separators, and formats nested lists through rustfmt's list machinery. Nested lists use import-specific config such as `imports_indent`, `imports_layout`, and trailing comma settings.

## Dependencies

The file depends on `rustc_ast::ast::{UseTreeKind, Visibility}`, `rustc_span` spans/symbols, `itertools::Itertools`, internal comment/list/rewrite/shape/sort/source-map/spanned/utils/visitor modules, and config types including `ImportGranularity`, `IndentStyle`, `StyleEdition`, and `Edition`.

## Integration Points

The visitor uses this module to format every `use` item. Import sorting/grouping code can call `UseTree::from_ast_with_normalization` and `normalize_use_trees_with_granularity` to compare or transform imports consistently with rendering. Attribute formatting is integrated through `rewrite_top_level`, which combines rewritten attributes and the `use` item while preserving comments between them.

## Risks

- The internal representation intentionally reconstructs spans; comments must be extracted before sorting or merging, and comments block many transformations.
- Alias handling is subtle: sorting mostly ignores aliases unless paths are otherwise identical, and merging discards aliases only at the root comparison point.
- Global path handling for leading `::` depends on edition and special empty identifier segments.
- Import granularity transformations can change grouping substantially; visibility, comments, and attributes are safeguards but also limit normalization.
- Sorting changes across `StyleEdition`, including raw identifier trimming and `version_sort`, can affect idempotence expectations.
- The test-only parser is deliberately not robust and should not be reused outside tests.

## Test/Build Signals

The local test module covers crate/module/one granularity merging, flattening, normalization, ordering, and `nest_trailing_self`. Important broader signals are rustfmt import snapshot tests with comments, aliases, visibility, attributes, leading global paths, edition-specific sorting, and macro/file-line contexts.
