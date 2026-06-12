# Research: sources/rust/src/tools/clippy/tests/ui/doc_suspicious_footnotes_include.txt

## Purpose
This is an include-file fixture consumed by the neighboring documentation-footnote test. Its purpose is to provide external Markdown text so the UI test can verify diagnostics across `include_str!`/included documentation content rather than only inline Rust comments.

## Important APIs/Data Structures
No Rust API surface is exported; this file is primarily attributes, comments, or fixture text.

## Control Flow
There is no meaningful runtime flow; compilation of attributes, item definitions, and expected diagnostics is the test behavior.

## Dependencies
None visible in the fixture. Lints explicitly involved include `doc_suspicious_footnotes`.

## Integration Points
Expected diagnostics are embedded with compiletest `//~` annotations (1 marker lines). The integration point is textual inclusion by the adjacent Rust fixture, so path stability matters as much as Rust syntax. It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
The strongest build signal is the presence of 1 expected diagnostic marker lines.

## Source Notes
The fixture has 13 source lines and 325 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
