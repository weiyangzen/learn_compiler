# Research: sources/rust/src/tools/clippy/tests/ui/empty_line_after/doc_comments.rs

## Purpose
This Clippy UI test fixture targets blank lines after outer attributes before an item, blank lines after doc comments before an item. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `first_in_crate`, `first_in_module`, `some_noop`, `indented`, `with_doc_and_newline`, `with_no_newline_and_comment`, `three_attributes`, `new_code`, `new_code2`, `function`, and 3 more. structs: `Multiple`, `LineComment`, `EmptyInBlockComment`, `BlockComment`. enums: `FooFighter`. traits: `Foo`. impls: `Foo for LineComment`, `LineComment`. derives under test: `Clone`, `Copy`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `first_in_crate`, `first_in_module`, `some_noop`, `indented`, `with_doc_and_newline`, `with_no_newline_and_comment`, `three_attributes`, `new_code`, and 4 more isolate individual trigger shapes. Modules `m`, `some_mod`, `some_inner_mod`, `misattributed`, `block_comments` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
None visible in the fixture. Lints explicitly involved include `empty_line_after_outer_attr`, `empty_line_after_doc_comments`.

## Integration Points
Lint configuration is declared through `warn(clippy::empty_line_after_outer_attr, clippy::empty_line_after_doc_comments)`. Expected diagnostics are embedded with compiletest `//~` annotations (12 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
The strongest build signal is the presence of 12 expected diagnostic marker lines.

## Source Notes
The fixture has 164 source lines and 2905 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
