# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render/macro_.rs

## Purpose

`render/macro_.rs` renders macro completions for path and pattern contexts. It decides whether to insert `!`, which delimiter pair to use for function-like macro snippets, how to label lookup text, and how to handle macro completions at an existing bang token.

## Important APIs/Data Structures

- `render_macro` is the path-completion entry point and reads `PathCompletionCtx` fields such as `PathKind::Use`, `has_macro_bang`, and `has_call_parens`.
- `render_macro_pat` adapts macro rendering for pattern completions.
- `guess_macro_braces` chooses `{}`, `[]`, or `()` from HIR preferred style or documentation examples.
- `label` and `banged_name` format display and lookup strings.

## Control Flow

Rendering first adjusts the replacement range if the cursor is immediately after an existing macro bang. It gathers docs and function-like status, guesses delimiters when needed, and decides whether a bang must be inserted. With snippet support and no existing call parens, it inserts `name!delim$0delim`; otherwise it inserts either `name!` or the escaped name. Imports from `RenderContext` are attached at the end.

## Dependencies

The renderer depends on HIR macro metadata (`kind`, `is_fn_like`, `preferred_brace_style`, `display`, `name`), `Documentation`, `PathCompletionCtx`, `PatternContext`, `CompletionItem`, and `RenderContext`.

## Integration Points

`render.rs` delegates `ScopeDef::Macro` here for both path and pattern completions. Attribute tests also rely on macro kind classification to avoid presenting builtin macros under the wrong completion kind.

## Risks

- Brace-style inference scans docs and can be affected by aliases, examples, or misleading text.
- Use paths must not insert bang or call delimiters.
- Existing bang/call-paren contexts need precise ranges to avoid duplicate `!` or delimiters.
- Macro aliases use local completion names while brace guessing may inspect original names.

## Test/Build Signals

Inline tests cover no unnecessary parens in use paths or existing calls, bang insertion, preferred macro braces, doc-based brace guessing, bang-token completion ranges, and missing macro argument completion. Attribute tests include a builtin macro regression ensuring macro kind filtering stays correct.
