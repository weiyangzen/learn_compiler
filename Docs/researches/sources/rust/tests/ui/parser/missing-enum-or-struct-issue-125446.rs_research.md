# Research: sources/rust/tests/ui/parser/missing-enum-or-struct-issue-125446.rs

## Purpose
`missing-enum-or-struct-issue-125446.rs` is a regression fixture for a parser issue. It exercises specific parser diagnostic or recovery behavior tied to the issue named in the filename. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/missing-enum-or-struct-issue-125446.rs`.

## Important APIs/Data Structures
- Struct declarations or struct-like syntax: definition
- Enum declarations or enum-like syntax: or

## Control Flow
- Compiletest parses the file as a crate and follows the top-level item/statement sequence until the intentional malformed construct.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 1 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Recovery tests are sensitive to cascaded errors: a small token-consumption change may add, remove, or reorder diagnostics.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 1 annotation(s) covering error.
