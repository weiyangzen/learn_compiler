# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics/test_data/reasonable_line_numbers_from_empty_file.txt

## Purpose
This expect fixture verifies that diagnostics for an empty Rust file produce a sane LSP range rather than underflowing or pointing to an impossible line. The case is a rustc `E0601` missing-main error.

## Important APIs/data structures
The fixture contains one `MappedRustDiagnostic` with range start and end at line `0`, character `0`, rustc code `E0601`, and a rustc error-index code description. There is no related information and no fix.

## Control flow
The associated mapper test feeds a diagnostic whose rustc span starts at the beginning of an empty file. `position` uses saturating conversion from rustc's one-based line and column numbers into LSP's zero-based positions.

## Dependencies
This fixture depends on `position`, `location`, rustc span fields, `lsp_types::Range`, and the expected debug format. It is loaded from the `reasonable_line_numbers_from_empty_file` test.

## Integration points
The behavior matters for editors because empty files are common during creation, and diagnostics must still be publishable through LSP without invalid ranges.

## Risks
Changing arithmetic in `position` could reintroduce line or column underflow. If rustc changes how it reports missing-main spans for empty files, this expected output may need adjustment.

## Test/build signals
The associated unit test passing confirms that empty-file diagnostics map to `(0, 0)` and still include rustc severity, code, source, and code-description metadata.
