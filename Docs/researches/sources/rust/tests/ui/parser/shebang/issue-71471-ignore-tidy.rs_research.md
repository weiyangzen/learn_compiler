# Research: sources/rust/tests/ui/parser/shebang/issue-71471-ignore-tidy.rs

## Purpose
`issue-71471-ignore-tidy.rs` is a shebang parser fixture. It exercises file-start shebang recognition and its interaction with attributes, comments, whitespace, and diagnostics. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/shebang/issue-71471-ignore-tidy.rs`.

## Important APIs/Data Structures
- The fixture is intentionally minimal and relies on malformed tokens or comments as its primary test data.

## Control Flow
- Compiletest parses the file as a crate and follows the top-level item/statement sequence until the intentional malformed construct.
- Inline `//~` annotations mark 1 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Shebang behavior depends on byte position at the start of the file, so whitespace or comment edits can change the test.

## Test/Build Signals
- Compiletest directives: //@ reference: shebang.position
- Inline expected diagnostics: 1 annotation(s) covering error.
