# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/syntax_helpers/format_string_exprs.rs

## Purpose

`format_string_exprs.rs` parses format-like strings that may contain inline expressions and extracts those expressions for assists and completions. It rewrites expression placeholders to plain `{}` in the output format string and returns the expression arguments separately.

## Important APIs and Data Structures

`Arg` represents extracted arguments as `Placeholder`, `Ident(String)`, or `Expr(String)`. `with_placeholders` converts extracted args into display strings, replacing `Placeholder` entries with `$1`, `$2`, etc. `parse_format_exprs(input)` returns `Ok((rewritten_format_string, Vec<Arg>))` or `Err(())` for malformed brace structure.

## Control Flow

`parse_format_exprs` uses a small state machine: `NotArg`, `MaybeArg`, `Expr`, `Ident`, `MaybeIncorrect`, and `FormatOpts`. It scans characters, preserves escaped `{{` and `}}`, records empty `{}` placeholders, treats single identifiers like `{ident}` as inline named format references that remain in output, extracts nontrivial expressions like `{expr + 42}` into `Arg::Expr`, preserves numeric positional arguments, and skips over format options after `:` until the closing brace. It tracks nested braces inside expressions to support record literals such as `{SomeStruct { val: 1 }}`.

## Dependencies

This file uses only the Rust standard library. It deliberately does not depend on HIR even though a FIXME notes that HIR now has some of this information.

## Integration Points

The parser feeds assists and completions that transform user-authored format strings, for example extracting inline format expressions into macro arguments while leaving valid Rust format syntax behind. `with_placeholders` provides snippet-friendly placeholder strings for arguments that still need user input.

## Risks

The parser is permissive and heuristic. It does not fully implement Rust format grammar, approximates identifier detection with character predicates, treats malformed unmatched braces as errors, and may misclassify future format syntax. It also intentionally keeps simple identifiers in the format string rather than extracting them, which consumers must understand.

## Test and Build Signals

The local tests cover normal strings, literal `$` text, expression extraction, debug formatting, positional and width parameters, padding, malformed braces, escaped braces, placeholders, nested record literals, precision, paths, raw identifiers, and mixed placeholders/expressions. Build signals are `ide-db` unit tests and assist/completion tests that depend on inline format-expression rewrites.
