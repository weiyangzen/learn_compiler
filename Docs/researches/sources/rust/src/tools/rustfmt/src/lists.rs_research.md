# Research: sources/rust/src/tools/rustfmt/src/lists.rs

## Purpose

`lists.rs` is rustfmt's shared engine for formatting comma-, pipe-, and separator-delimited lists while preserving comments between items. It is used by items, expressions, imports, macro definitions, match arms, function parameters, struct literals, enum variants, and where clauses. The file separates two concerns: turning AST elements plus source gaps into `ListItem`s, and writing those items according to a selected list tactic.

## Important APIs and Data Structures

- `ListFormatting` is the builder-style configuration object for list emission. It stores tactic, separator text, trailing separator policy, separator placement, shape, newline preservation, nested-import behavior, comment alignment, and config.
- `ListItem` stores a rewritten item plus optional pre-comment, post-comment, comment style, and extra-newline signal.
- `ListItemCommentStyle` distinguishes inline-preservable block comments from comments that must live on a separate line.
- `Separator` abstracts comma and vertical-bar width for tactic calculation.
- `definitive_tactic` turns a configured `ListTactic` into a final `DefinitiveListTactic` based on item widths, comments, multiline items, and available width.
- `write_list` emits the final string.
- `itemize_list` returns a `ListItems` iterator that extracts comments and item rewrites from spans.
- Struct-literal helpers `struct_lit_shape`, `struct_lit_tactic`, `shape_for_tactic`, and `struct_lit_formatting` package common field-list decisions.

## Control Flow

Callers normally build `ListItem`s through `itemize_list`. The iterator tracks the previous span end and the next item start, extracts pre-comments from the gap before an item, extracts post-comments from the gap after an item, detects extra blank lines, and invokes the caller-provided rewrite function for the item body. It can deliberately skip the last item when callers need to leave trailing text untouched.

After itemization, callers choose a tactic with `definitive_tactic` or pass one directly through `ListFormatting`. `write_list` iterates over substantial items, decides whether the separator belongs before or after the item, applies horizontal, vertical, mixed, or special macro spacing, rewrites pre-comments and post-comments, aligns post-comments when configured, preserves extra blank lines when requested, and returns the composed list string.

Comment-specific helpers parse the source gaps. `extract_pre_comment` decides whether a leading block comment may stay on the same line. `get_comment_end` locates where a post-comment ends relative to separators, terminators, newlines, and block comments. `extract_post_comment` strips separators and whitespace around actual comments. `has_extra_newline` detects intentionally separated groups.

## Dependencies

The file depends on `rustc_span` for byte spans, `comment` utilities for uncommented searches and comment rewriting, `config::lists` for tactic enums, `rewrite` for rewrite errors/results, `shape` for width/indent, `utils` for width and newline calculations, and `visitor::SnippetProvider` for source text.

## Integration Points

`items.rs` uses this file for enum variants, function parameters, where predicates, struct fields, and item bodies. `matches.rs` uses it to preserve comments between match arms. `macros.rs` uses it for macro definition branches. Other rustfmt modules use the same list machinery for arrays, calls, imports, patterns, and expressions, which makes changes here high impact.

The struct-literal helpers are a compact integration API for expression formatting: they compute horizontal and vertical shapes, select a tactic from config, and return a `ListFormatting` instance with the correct trailing comma and newline behavior.

## Risks

The largest risk is comment misattribution. Pre- and post-comments are inferred from raw source gaps and separators, so unusual block comments, line comments with trailing separators, nested comments, or match arms without commas can attach to the wrong item. Width calculations combine Unicode widths, separators, comments, indentation, and already-rewritten multiline items; mistakes can select horizontal layout when vertical layout is required.

This checked-out copy shows a duplicated `white_space` binding in `extract_post_comment`; if present in the active build, that is a local compile risk. Behaviorally, the duplicated line does not describe intended list formatting.

## Test and Build Signals

Tests should cover horizontal, vertical, mixed, and special macro tactics; front and back separator placement; trailing comma policies; aligned and unaligned post-comments; blank-line preservation; Unicode width; and comments before/after separators. Build signals should include compiling all callers, because `ListFormatting` and `ListItem` are crate-internal but widely used. UI tests for imports, match arms, structs, enum variants, function params, and where clauses are strong regression indicators.
