# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/folding_ranges.rs

## Purpose

This file implements rust-analyzer's IDE folding-range computation for a parsed Rust `SourceFile`. It detects foldable syntactic regions such as blocks, function bodies with multiline parameter lists, argument and generic lists, arrays, where clauses, return types, match arms, comment groups, manual `// region:` markers, and consecutive item runs like `use`, `mod`, `const`, `static`, type aliases, and `extern crate` declarations.

## Important APIs/Data Structures

The public data model is `Fold`, which contains a `TextRange`, a `FoldKind`, and optional `collapsed_text`. `FoldKind` classifies folds into editor-facing categories, including simple structural kinds and value-bearing kinds for statement and tail-expression collapsed text.

The main API is `pub(crate) fn folding_ranges(file: &SourceFile, add_collapsed_text: bool) -> Vec<Fold>`. Important helpers include `fold_kind`, `collapsed_text`, `collapse_expr`, `contiguous_range_for_item_group`, `contiguous_range_for_comment`, `fold_range_for_multiline_match_arm`, and `eq_visibility`.

## Control Flow

`folding_ranges` walks `file.syntax().descendants_with_tokens()` once. For each element, it first asks `fold_kind` whether the syntax element is intrinsically foldable, then only emits that fold if the element spans multiple lines. Functions receive special handling: if a function has a multiline parameter list and a body, the fold starts at the `fn` token instead of leading documentation comments and ends at the body.

If no direct structural fold is emitted, token handling processes comments. Region markers are tracked with a LIFO stack so nested regions are supported. Ordinary line comments are grouped by adjacent same-flavor comments without blank lines. Node handling separately groups consecutive same-kind items with matching visibility and folds multiline match-arm expressions that do not already have a foldable inner kind.

Collapsed text is optional and only generated when requested. It is limited to simple expression families and a maximum length, with argument lists summarized as `(…)` or `()`.

## Dependencies

The implementation depends on `syntax` AST/token APIs, `SourceFile`, `SyntaxElement`, `TextRange`, and `TextSize`. It uses `match_ast!` for AST dispatch and `syntax_helpers::node_ext::vis_eq` to compare visibility. `FxHashSet` tracks visited comments and nodes so grouped folds are emitted once.

## Integration Points

The result is consumed by the IDE layer that serves editor folding ranges. Fold categories map to downstream UI or protocol concepts through the `FoldKind` enum, while `collapsed_text` supports compact previews for folded statements and tail expressions. The tests use rust-analyzer fixture extraction with `<fold ...>` tags, showing the file is integrated into the IDE test harness rather than a standalone parser utility.

## Risks

The file relies on syntax shape details, so parser changes can alter fold classification or ranges. Grouping item runs by same visibility is intentionally conservative, but changes to attributes, whitespace handling, or visibility equivalence may shift expected folds. Collapsed text is deliberately limited; adding expression support risks producing misleading or too-long previews. Region folding is comment-text based and only recognizes exact prefixes after trimming leading whitespace.

## Test/Build Signals

The embedded test module covers function folds, comments, imports, modules, structs, traits, macros, match arms, arrays, region nesting, consecutive items, where clauses, return types, generics, doc comments, tail expressions, let statements, and the disabled collapsed-text path. These tests compare exact fold counts, ranges, kinds, and collapsed text, making them strong signals for regressions in editor-visible behavior.
