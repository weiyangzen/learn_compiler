# Research: sources/rust/src/tools/clippy/tests/ui/empty_line_after/outer_attribute.rs

## Purpose
This Clippy UI test fixture targets blank lines after outer attributes before an item, blank lines after doc comments before an item. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `first_in_crate`, `with_one_newline_and_comment`, `with_no_newline_and_comment`, `with_one_newline`, `with_two_newlines`, `comment_before_empty_line`, `isolated_comment`, `function`, `foo`, `main`. structs: `Foo`, `EmptyLineInBlockComment`, `BlockComment`, `Args`. enums: `Baz`, `FooFighter`, `Aligned`. traits: `Bazz`. derives under test: `Clone`, `Copy`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `first_in_crate`, `with_one_newline_and_comment`, `with_no_newline_and_comment`, `with_one_newline`, `with_two_newlines`, `comment_before_empty_line`, `isolated_comment`, `function`, and 1 more isolate individual trigger shapes. Modules `two_lines`, `foo`, `issue_14980` group related examples and keep similarly named items from colliding.

## Dependencies
`proc_macro_attr`. Lints explicitly involved include `empty_line_after_outer_attr`, `empty_line_after_doc_comments`.

## Integration Points
Compiletest directives: `//@aux-build:../auxiliary/proc_macro_attr.rs`. Lint configuration is declared through `warn(clippy::empty_line_after_outer_attr, clippy::empty_line_after_doc_comments)`. Expected diagnostics are embedded with compiletest `//~` annotations (10 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 10 expected diagnostic marker lines.

## Source Notes
The fixture has 129 source lines and 1940 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
