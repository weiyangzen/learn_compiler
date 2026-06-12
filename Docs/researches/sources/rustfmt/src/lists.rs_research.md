# Research: sources/rustfmt/src/lists.rs

## Purpose

`lists.rs` is rustfmt's shared engine for formatting comma-, pipe-, and separator-delimited lists with comments. It is used by item, match, macro, import, struct-literal, parameter, and where-clause formatters to choose horizontal, vertical, mixed, or special list layouts while preserving pre-comments, post-comments, extra blank lines, and trailing separators.

## Important APIs/data structures

- `ListFormatting<'a>` is a builder-style configuration object for list rendering. It records the definitive tactic, separator string, trailing separator policy, separator placement, shape, newline preservation, nested import behavior, comment alignment, and `Config`.
- `ListItem` holds one rewritten list element plus optional pre/post comments, comment style, and an extra-newline marker. Helpers report multiline/comment state and expose the rewritten item.
- `ListItemCommentStyle` distinguishes same-line comments, different-line comments, and no comments.
- `Separator` describes comma and vertical-bar separator widths used by tactic decisions.
- `definitive_tactic` resolves a configured `ListTactic` into `Horizontal`, `Vertical`, or `Mixed` based on comments, item widths, separator widths, and available width.
- `write_list` renders a sequence of `ListItem`s using `ListFormatting`.
- `ListItems` plus `itemize_list` turn AST/spanned items into `ListItem`s by extracting snippets before and after each item.
- Comment utilities `extract_pre_comment`, `extract_post_comment`, `get_comment_end`, and `has_extra_newline` classify surrounding source text.
- Struct-literal helpers `struct_lit_shape`, `struct_lit_tactic`, `shape_for_tactic`, and `struct_lit_formatting` package common list policy for struct-like fields.

## Control flow

Callers generally create `ListItem`s with `itemize_list`, collect them if tactic selection is needed, choose a `DefinitiveListTactic` with `definitive_tactic` or a domain-specific rule, build `ListFormatting`, then call `write_list`.

`ListItems::next` reads the span between the previous item and the current item for pre-comments, reads from the current item to the next item or list terminator for post-comments, computes whether extra blank lines existed, updates the previous-span cursor, and returns a `ListItem`. The `leave_last` flag can force the last item to skip formatting.

`write_list` iterates over substantial items, decides whether to add front/back separators, inserts spaces or newlines according to the tactic, rewrites pre-comments and post-comments, aligns post-comments when configured, preserves blank lines for vertical lists, and propagates rewrite errors from failed items or comments. Mixed layout maintains a `line_len` cursor and forces newlines when the next item would overflow, after post-comments, or around nested imports.

## Dependencies

The module depends on `rustc_span` for byte spans, `comment` for comment discovery/rewriting, `config::lists` for tactics and separator policies, `rewrite` for `RewriteResult`, `shape` for indentation/budget, `utils` for width/newline/span helpers, and `visitor::SnippetProvider` for source extraction.

## Integration points

`items.rs` uses `itemize_list`, `definitive_tactic`, and `write_list` for enum variants, function parameters, where predicates, and related item lists. `matches.rs` uses it to render match arms with comments and preserved blank lines. `macros.rs` uses it for macro definition branches. Other rustfmt modules can share `struct_lit_*` helpers to keep struct literal and struct-like list formatting consistent.

## Risks

- Span boundaries are critical: incorrect `get_lo`, `get_hi`, terminator, or separator inputs can attach comments to the wrong item.
- `extract_post_comment` has many separator/comment edge cases, including last-item inline comments that end with separators.
- Comment alignment depends on Unicode width and last-line width calculations; changes can create max-width regressions.
- Mixed layout mutates trailing separator decisions when a newline is introduced, so small tactic changes can alter trailing-comma behavior.
- `leave_last` converts the final item to `SkipFormatting`, which is correct only for callers that intentionally preserve the final source item.

## Test/build signals

There are no local unit tests in this file. Coverage is indirect through formatter tests for parameters, fields, imports, macros, matches, enums, where clauses, trailing comma policy, and comment preservation. Build failures are likely if `Config` list enums, `Shape`, or span APIs change.
