# Research: sources/rust/src/tools/clippy/tests/ui/doc_broken_link.rs

## Purpose
This Clippy UI test fixture targets broken intra-doc links. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `doc_ignore_link_false_positive_1`, `doc_ignore_link_false_positive_2`, `doc_valid_link`, `doc_valid_link_url_invalid_char`, `doc_valid_link_broken_text`, `doc_valid_link_broken_url_tag_two_lines_first`, `doc_valid_link_broken_url_tag_two_lines_second`, `doc_valid_link_broken_url_tag_three_lines`, `doc_invalid_link_broken_url_scheme_part`, and 2 more. structs: `FakeType`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `doc_ignore_link_false_positive_1`, `doc_ignore_link_false_positive_2`, `doc_valid_link`, `doc_valid_link_url_invalid_char`, `doc_valid_link_broken_text`, `doc_valid_link_broken_url_tag_two_lines_first`, `doc_valid_link_broken_url_tag_two_lines_second`, `doc_valid_link_broken_url_tag_three_lines`, and 3 more isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
None visible in the fixture. Lints explicitly involved include `doc_broken_link`.

## Integration Points
Lint configuration is declared through `warn(clippy::doc_broken_link)`. Expected diagnostics are embedded with compiletest `//~` annotations (4 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
The strongest build signal is the presence of 4 expected diagnostic marker lines.

## Source Notes
The fixture has 72 source lines and 3065 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
