# Research: sources/rust/src/tools/rustfmt/src/matches.rs

## Purpose

`matches.rs` formats `match` expressions, including match conditions, arm lists, arm attributes, patterns, guards, bodies, leading pipes, comments, and trailing commas. It also supports prefix `match expr { ... }` and postfix `.match { ... }` forms through `rustc_ast::MatchKind`.

## Important APIs and Data Structures

- `rewrite_match` is the crate-internal entry point for full match expression formatting.
- `ArmWrapper` wraps `ast::Arm` so match arms can participate in generic list formatting and span handling.
- `arm_comma` centralizes trailing-comma decisions for match arm bodies.
- `collect_beginning_verts` preserves or normalizes leading `|` positions on patterns.
- `rewrite_match_arms` itemizes arms through `lists.rs` and writes them as a vertical list.
- `rewrite_match_arm` formats one arm's attributes, leading pipe, pattern, guard, and body.
- `flatten_arm_body`, `block_can_be_flattened`, and `can_flatten_block_around_this` decide when a simple block body can be collapsed around its expression.
- `rewrite_guard` lays out `if` guards on the pattern line or a continuation line.

## Control Flow

`rewrite_match` first rewrites the condition with a shape that ignores outer RHS overhead. It chooses the space or newline before the opening brace from `control_brace_style`, condition multiline state, and available width. It formats inner attributes, locates the opening brace, and either emits an empty match or delegates arm formatting to `rewrite_match_arms`.

`rewrite_match_arms` computes arm indentation from `match_arm_indent`, wraps every arm with last-arm and leading-pipe metadata, and passes the wrappers through `itemize_list` using `|` as the separator marker for comment extraction. It then calls `write_list` with an empty separator because commas are handled inside each arm rewrite.

`rewrite_match_arm` handles skip attributes by returning the original arm snippet plus computed comma. Otherwise it rewrites attributes, patterns, and guards, recombines missing comments between attributes and patterns, and calls `rewrite_match_body`. Body formatting tries same-line `pat => body` first when allowed, then next-line layout, optionally wrapping non-block bodies in blocks depending on `match_arm_blocks`. Arrow comments between `=>` and the body are rewritten and force multiline placement.

## Dependencies

The file depends on rustc AST match types and spans, `tracing::debug`, and internal modules:

- `expr` for expression formatting, block classification, condition formatting, and RHS layout preference.
- `lists` for arm comment extraction and list emission.
- `comment` for missing-comment combination and arrow-comment rewriting.
- `config` for brace style, indent style, leading pipes, style edition, trailing comma, and match-arm options.
- `rewrite`, `shape`, `source_map`, `spanned`, and `utils` for rewrite plumbing, spans, widths, comments, and semicolon decisions.

## Integration Points

Expression formatting calls `rewrite_match` when it encounters a match expression. `lists.rs` supplies the comment-preserving arm list abstraction. Configuration integration is broad: `match_arm_indent`, `match_arm_leading_pipes`, `match_block_trailing_comma`, `match_arm_blocks`, `control_brace_style`, `force_multiline_blocks`, trailing comma policy, and style edition all alter output.

The body formatter calls back into general expression formatting via `format_expr`, so match arms can contain any expression subtree and inherit the broader rustfmt expression behavior.

## Risks

The main risks are semantic-looking layout ambiguities and comment placement. The formatter avoids putting `if` bodies on the same line as arms because `pat => if cond { ... }` can be visually confused with `pat if cond => ...`. Flattening simple blocks must not erase unsafe blocks, labels, macro expression statements, attributes, or comments. Comma handling differs for block bodies, unsafe blocks, last arms, and configured trailing-comma behavior.

Arrow comments and guard comments are also sensitive: comments between `=>` and the body force multiline output, and style-edition-specific uncommented search is used to avoid matching nested arrows in guards.

## Test and Build Signals

Tests should cover empty matches with and without comments, inner attributes, prefix and postfix matches, leading pipe modes, guards with multiline patterns, skipped arms, arrow comments, block and non-block arm bodies, block flattening, unsafe/labeled blocks, macro-call bodies, last-arm comma behavior, and `match_arm_blocks` across style editions. Build signals include rustfmt compilation and UI tests for match formatting under both block and visual indent styles.
