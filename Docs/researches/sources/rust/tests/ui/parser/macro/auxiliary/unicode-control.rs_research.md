# Research: sources/rust/tests/ui/parser/macro/auxiliary/unicode-control.rs

## Purpose
`unicode-control.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/macro/auxiliary/unicode-control.rs`.

## Important APIs/Data Structures
- Function items: create_rtl_in_string, forward_stream, recollect_stream
- Use paths: proc_macro::*
- Attributes/crate directives: #![allow(text_direction_codepoint_in_literal)]; 
#[proc_macro]
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- Compiletest parses the file as a crate and follows the top-level item/statement sequence until the intentional malformed construct.
- No inline diagnostic anchors are present; pass/fail behavior is inferred from compiletest directives and filename.

## Dependencies
- External crates declared: proc_macro
- Auxiliary macro fixture intended to be consumed by another UI test.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Macro parsing integration covers token-tree collection before or during parser recovery.

## Risks
- Because this fixture has few or no inline errors, its intent can be easy to weaken accidentally during parser refactors.
- Macro parser fixtures can be affected by both parser changes and macro-fragment validation changes.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- No `//~` inline diagnostic annotations were found.
