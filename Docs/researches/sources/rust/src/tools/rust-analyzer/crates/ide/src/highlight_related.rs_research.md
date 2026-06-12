# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/highlight_related.rs

## Purpose

This file implements rust-analyzer's "Highlight Related" feature. Depending on the cursor token and configuration, it highlights references, definitions, closure captures, exit points, break/continue targets, async yield points, branch result expressions, unsafe operations, and some trait-associated item usages in the current file.

## Important APIs/Data Structures

`HighlightedRange` pairs a `TextRange` with a `ReferenceCategory`. `HighlightRelatedConfig` gates references, exit points, break points, closure captures, yield points, and branch exit points. The central API is `pub(crate) fn highlight_related(sema, config, FilePosition) -> Option<Vec<HighlightedRange>>`.

Important helpers include `highlight_references`, `highlight_closure_captures`, `highlight_branch_exit_points`, `highlight_exit_points`, `highlight_break_points`, `highlight_yield_points`, `highlight_unsafe_points`, `find_defs`, `original_frange`, `merge_map`, and the macro-aware expression walker `WalkExpandedExprCtx`.

## Control Flow

The entry point parses the editioned file, picks the best cursor token, then dispatches by token kind and enabled config. It prioritizes structural tokens like `?`, `fn`, `return`, `->`, `match`, `=>`, `if`, `await`, `async`, loop tokens, unsafe blocks, closure bars, and `move`. If no special token mode applies and reference highlighting is enabled, it resolves definitions and highlights usages.

Reference highlighting resolves implicit format args or exact macro-descended identifiers, searches usages in the current file, includes self references, highlights local declarations with write categories for mutable locals, and has special trait logic for where-clause/type-param/use-tree trait-associated item references. Structural highlighting reuses navigation-scope helpers from `goto_definition`, maps macro-expanded ranges back to original files, and walks expanded expressions to include macro-generated exit or break points.

## Dependencies

The implementation depends on HIR `Semantics`, editioned file IDs, HIR file IDs, `Definition` search APIs, `SearchScope`, `FileReference`, and `ReferenceCategory`. It relies heavily on `ide_db::syntax_helpers::node_ext` for loop finding, tail expression walking, closure/block context checks, label comparison, and macro-aware expression traversal. It also depends on `goto_definition::find_fn_or_blocks` and `goto_definition::find_branch_root` for control-flow scope consistency.

## Integration Points

The feature backs editor related-symbol highlighting for the analysis API. It is integrated with reference search, macro expansion upmapping, unsafe-operation analysis, closure capture information from inferred closure types, and the same control-flow scope logic used by go-to-definition keyword navigation. Its outputs are current-file `HighlightedRange` values suitable for editor decorations.

## Risks

The file combines semantic search with syntax-driven control-flow walking, so regressions can come from either HIR resolution or AST shape changes. Macro expansion upmapping is a recurring risk because highlights must appear in original user files. The `ReferenceCategory` is acknowledged as imprecise for non-reference ranges, and config dispatch can hide behavior if callers disable a category. Walking expanded expressions must avoid crossing into nested closures, async/const blocks, loops, and labelled blocks incorrectly.

## Test/Build Signals

The embedded tests use fixture annotations and an all-enabled config to compare exact highlighted ranges and reference categories. Coverage includes references, mutable writes, async/await yield points, function and try-block exit points, branch exits, loops and labels, closure captures, trait-associated item highlighting, unsafe blocks and operations, macro expansion behavior, and feature-category config paths.
