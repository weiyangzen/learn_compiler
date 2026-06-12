# Research: sources/rustfmt/src/header.rs

## Purpose

This module formats declaration headers made from consecutive keywords and tokens, such as visibility, qualifiers, and identifiers. Headers are normally placed on one line, while preserving comments between header parts.

## Important APIs and Data Structures

- `format_header(context, shape, parts)` combines `HeaderPart` values into a formatted header string.
- `HeaderPart<'a>` stores a snippet and its source `Span`.
- `HeaderPart::new` constructs arbitrary parts.
- `HeaderPart::ident` creates a part from a rustc identifier using rustfmt identifier rewriting.
- `HeaderPart::visibility` formats `pub`, inherited, and restricted visibility forms.

## Control Flow

`format_header` switches to infinite width, filters empty parts, seeds the result with the first remaining part, and then combines each subsequent part with the previous span. If the between-span contains comments, it appends the original comment snippet and the next part. Otherwise it calls `combine_strs_with_missing_comments` and falls back to inserting a single space if combination fails.

`HeaderPart::visibility` maps public and inherited visibility directly. Restricted visibility rewrites path segments, drops the leading global segment when needed, and inserts `in ` for non-keyword paths.

## Dependencies

The module depends on `rustc_ast`, `rustc_span`, `tracing`, comment helpers, `RewriteContext`, `Shape`, and `rewrite_ident`.

## Integration Points

Declaration-formatting modules can build ordered `HeaderPart` lists and delegate spacing/comment handling to this module. It centralizes visibility rendering and avoids each item formatter needing to duplicate comment-sensitive keyword joining.

## Risks

The function intentionally forces infinite width, so it will not wrap long headers except where existing comments force multiline text. Comment handling preserves snippets in a direct way when comments are detected, which may keep odd original spacing. Restricted visibility has a FIXME for comments around parentheses, so unusual `pub(...)` source trivia may not be preserved perfectly.

## Test and Build Signals

There are no local tests in this file. Its behavior is likely covered through item-formatting integration tests for functions, traits, impls, statics, constants, and restricted visibility. Build signals come from rustc AST visibility/path shape compatibility.
