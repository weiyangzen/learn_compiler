# Research: sources/rustfmt/src/matches.rs

## Purpose

`matches.rs` formats Rust match expressions, including prefix and postfix match syntax, match conditions, inner attributes, match arms, leading pipes, guards, arm bodies, comments around arrows, block flattening, and trailing comma policy.

## Important APIs/data structures

- `rewrite_match` is the module entry point. It formats the match condition, braces, inner attributes, indentation, and arm list.
- `ArmWrapper<'a>` wraps `ast::Arm` so match arms can participate in `itemize_list`/`write_list`; it adjusts the span to include an optional leading `|`.
- `arm_comma` decides whether an arm body needs a comma based on `trailing_comma`, `match_block_trailing_comma`, whether the body is a default block, and whether the arm is last.
- `collect_beginning_verts` detects source arms beginning with `|` for `MatchArmLeadingPipe::Preserve`.
- `rewrite_match_arm` formats attributes, leading pipe, pattern, guard, missing comments, and body.
- `flatten_arm_body`, `block_can_be_flattened`, and `can_flatten_block_around_this` decide whether single-expression blocks can be collapsed for arm bodies.
- `rewrite_match_body` chooses same-line or next-line arm body layout and handles comments between `=>` and the body.
- `rewrite_guard` formats `if` guards either on the pattern line or on a following line.

## Control flow

`rewrite_match` first formats the condition with a shape that ignores upper-expression RHS overhead, chooses either a space or newline before `{` from `control_brace_style` and condition width, computes arm indentation from `match_arm_indent`, rewrites inner attributes, and finds the opening brace position. Empty matches with only whitespace become `match cond {}`; empty matches with comments fall back to the original snippet.

For nonempty matches, `rewrite_match_arms` computes an arm shape, zips arms with last-arm flags and leading-pipe positions, itemizes them using `|` as a separator for comment extraction, and writes them with an empty separator because commas are embedded in each arm rewrite.

`rewrite_match_arm` preserves skipped arms verbatim plus the appropriate comma, formats attributes, decides leading pipe text from configuration, rewrites patterns under a shape that reserves room for `=>` and block labels, formats guards, combines missing comments, and calls `rewrite_match_body`.

`rewrite_match_body` optionally flattens simple block bodies, computes comma and brace behavior, extracts comments after `=>`, tries a same-line body first when allowed, tries a next-line body as fallback, compares both with `prefer_next_line`, and collapses empty blocks to `{}` when possible. Non-block expression arms can be wrapped in blocks when `match_arm_blocks` is enabled.

## Dependencies

The module depends on rustc AST match types and spans, `comment` for missing-comment and arrow-comment handling, `config` for match/brace/list style, `expr` for expression formatting and block simplicity checks, `lists` for arm list rendering, `rewrite` for the standard rewrite contract, `shape` for width/indent budgets, `source_map` for span lookup, and `utils` for skip detection, width, semicolons, and inner attributes.

## Integration points

Expression formatting calls `rewrite_match` when it sees a match expression. Pattern, guard, and body rewrites delegate back into the generic `Rewrite` and expression machinery. Match arms reuse `lists.rs` to preserve comments and blank lines between arms. Config fields such as `match_arm_indent`, `match_arm_leading_pipes`, `match_arm_blocks`, `match_block_trailing_comma`, `control_brace_style`, and style edition directly affect output.

## Risks

- Flattening is intentionally conservative but depends on AST shape and comments; a mistaken flatten can change readability or lose required braces.
- Arrow comment extraction searches for `=>`; pre-2024 behavior uses `rfind`, while later style editions use uncommented search, so edition changes are sensitive.
- `arm_comma` is tied to block kinds and trailing-comma config; regressions can create syntactically valid but style-inconsistent arms.
- Empty matches with comments are left unchanged, which protects comments but means those spans may remain unformatted.
- Leading pipe preservation relies on snippets beginning with `|`, so unusual whitespace or comments before a pattern can affect detection.

## Test/build signals

There are no local tests in this file. Signals come from rustfmt match-expression tests covering guards, leading pipes, comments, block arms, empty matches, postfix match syntax, style editions, and trailing comma options. Build health depends on rustc AST `MatchKind`, arm/body shape, and `ExprKind` variants staying compatible.
