# Research: sources/rust/src/tools/clippy/clippy_lints/src/write/literal.rs

## Purpose
This file implements `PRINT_LITERAL` and `WRITE_LITERAL` logic that folds literal arguments formatted with `{}` into the format string.

## Important APIs/Data Structures
- `check` scans `FormatArgs` templates and arguments.
- `format_arg_piece_span`, `relocalize_format_args_indexes`, `extract_str_literal`, `conservative_unescape`, and `escape_braces` support safe multipart suggestions.
- `UnescapeErr` distinguishes cases that should lint without autofix from cases that should be ignored.

## Control Flow
The checker counts argument use, then finds display placeholders with default formatting whose corresponding argument is a non-expanded string, char, or bool literal used once. It computes a literal replacement compatible with raw or normal format strings, removes the argument with `format_arg_removal_span`, replaces the placeholder, and updates numeric positional indexes affected by removed arguments. If any candidate exists, it emits a lint on the literal span with a machine-applicable multipart suggestion when possible.

## Dependencies
It uses rustc AST `FormatArgs`, placeholder/options/count structures, token literal kinds, spans, Clippy diagnostics, format-argument removal helpers, and parent lint constants.

## Integration Points
`write/mod.rs` invokes this helper for print/eprint/write/writeln-family macros after resolving macro call identity and retrieving `FormatArgs` from shared storage.

## Risks
Raw string escaping, unicode escape preservation, positional argument relocalization, and argument-removal spans are delicate. The helper bails out on unsupported literals or unsafe raw-string transformations to avoid broken suggestions.

## Test/Build Signals
Tests should cover string/char/bool literals, raw format strings, raw literal arguments, braces and unicode escapes, repeated arguments, named and numbered arguments, width/precision indexes, and comments/format options. Build signals include format-args AST structure changes.
