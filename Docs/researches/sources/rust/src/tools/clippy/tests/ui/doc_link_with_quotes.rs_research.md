# Research: sources/rust/src/tools/clippy/tests/ui/doc_link_with_quotes.rs

## Purpose
This Clippy UI test fixture targets intra-doc links surrounded by quotes. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `foo`, `foo2`, `bar`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `foo`, `foo2`, `bar` isolate individual trigger shapes.

## Dependencies
None visible in the fixture. Lints explicitly involved include `doc_link_with_quotes`.

## Integration Points
Lint configuration is declared through `warn(clippy::doc_link_with_quotes)`. Expected diagnostics are embedded with compiletest `//~` annotations (2 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
The strongest build signal is the presence of 2 expected diagnostic marker lines.

## Source Notes
The fixture has 22 source lines and 334 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
