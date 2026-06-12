# Research: sources/rust/src/tools/clippy/tests/ui/doc_suspicious_footnotes_include.rs

## Purpose
This Clippy UI test fixture targets doc suspicious footnotes. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
No Rust API surface is exported; this file is primarily attributes, comments, or fixture text.

## Control Flow
There is no meaningful runtime flow; compilation of attributes, item definitions, and expected diagnostics is the test behavior.

## Dependencies
`included companion file`. Lints explicitly involved include `doc_suspicious_footnotes`.

## Integration Points
Compiletest directives: `//@ error-in-other-file: footnote`, `//@ no-rustfix`. Lint configuration is declared through `warn(clippy::doc_suspicious_footnotes)`. It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works. Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
`//@no-rustfix` disables automatic fix verification for cases requiring multiple passes or intentionally unstable suggestions.

## Source Notes
The fixture has 4 source lines and 153 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
