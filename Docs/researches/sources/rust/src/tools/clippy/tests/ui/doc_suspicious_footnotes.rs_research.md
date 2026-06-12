# Research: sources/rust/src/tools/clippy/tests/ui/doc_suspicious_footnotes.rs

## Purpose
This Clippy UI test fixture targets doc suspicious footnotes, needless raw string hashes. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `footnotes`, `footnotes2`, `footnotes3`, `footnote4`, `footnotes_attrs`, `foo`. structs: `Foo`, `MultiFragmentFootnote`. impls: `Foo`.

## Control Flow
Helper/test functions such as `footnotes`, `footnotes2`, `footnotes3`, `footnote4`, `footnotes_attrs`, `foo` isolate individual trigger shapes. Modules `multiline` group related examples and keep similarly named items from colliding.

## Dependencies
None visible in the fixture. Lints explicitly involved include `doc_suspicious_footnotes`, `needless_raw_string_hashes`.

## Integration Points
Lint configuration is declared through `warn(clippy::doc_suspicious_footnotes)`, `allow(clippy::needless_raw_string_hashes)`. Expected diagnostics are embedded with compiletest `//~` annotations (12 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
The strongest build signal is the presence of 12 expected diagnostic marker lines.

## Source Notes
The fixture has 162 source lines and 4201 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
