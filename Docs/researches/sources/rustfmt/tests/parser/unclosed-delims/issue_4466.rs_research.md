# Research: sources/rustfmt/tests/parser/unclosed-delims/issue_4466.rs

## Purpose
This parser fixture contains syntax used to validate rustfmt's handling of parser diagnostics. It is intentionally valid or invalid depending on its issue case so tests can confirm errors are surfaced without panics.

## Important APIs/Data Structures
- Symbols declared: main, a_func.
- Module declarations: none.
- Comment/context clue: no leading comment summary.

## Control Flow
If this is an entry file, rustfmt parses it and may follow module declarations. If it is the invalid child file, parsing should fail and be wrapped in the expected session/parser error state.

## Dependencies
It depends on the parser tests in `src/test/parser.rs` and on any sibling module files declared by `mod` statements. No external runtime dependency is relevant.

## Integration Points
The fixture is passed to `Session::format` by parser regression tests, which inspect either `ModuleResolutionErrorKind::ParseError` or `session.has_parsing_errors()`.

## Risks
Accidentally fixing invalid syntax, changing it to produce a different diagnostic path, or adding syntax that fails earlier can invalidate the regression. Exact file names matter for error-path assertions.

## Test/Build Signals
A passing signal is the expected parser-error flag or module-resolution parse error. A failure means diagnostics were hidden, reclassified, or the fixture no longer triggers the intended parser condition.
