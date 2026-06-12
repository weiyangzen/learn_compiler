# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/join_absolute_paths.rs

## Purpose
Warns when `Path` or `PathBuf` `.join()` receives a string literal starting with `/` or `\`, because an absolute path component replaces the existing base path.

## Important APIs/Data Structures
The entry point is `check(cx, recv, join_arg, expr_span)`. It handles cooked and raw string styles through `LitKind::Str` and `StrStyle`.

## Control Flow
The function checks the receiver type is `Path` or `PathBuf`, peels initializer wrappers on the argument, then requires a string literal whose contents start with a path separator. It emits `JOIN_ABSOLUTE_PATHS`, notes replacement behavior, suggests removing the leading separator, and suggests `PathBuf::from(arg)` if the absolute path is intentional.

## Dependencies
Uses Clippy diagnostics, snippets, `expr_or_init`, type diagnostic names, AST literal data, HIR expressions, and spans.

## Integration Points
Called for `join` method analysis in the methods lint pass. It depends on the caller passing the full expression span for the alternate `PathBuf::from` suggestion.

## Risks
Handling backslashes differs between raw and cooked literals, so string-style handling is important. Applicability is unspecified because intent cannot be known.

## Test/Build Signals
Tests should include Unix separators, Windows-style backslashes, raw strings, normal escaped strings, nonliteral arguments, and non-`Path` receivers.
