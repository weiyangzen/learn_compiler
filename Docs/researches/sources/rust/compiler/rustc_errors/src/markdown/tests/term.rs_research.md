# Research: sources/rust/compiler/rustc_errors/src/markdown/tests/term.rs

## Purpose
This file tests terminal rendering for the lightweight markdown module. It focuses on wrapping behavior and golden output for a representative markdown input file.

## Important APIs and data structures
Constants include `INPUT` from `input.md`, `OUTPUT_PATH` pointing at `output.stdout`, `TEST_WIDTH` set to 80, and long `TXT`/`WRAPPED` strings for wrapping assertions. Tests use private renderer functions and thread-local width state through inclusion from `term.rs`.

## Control flow
`test_wrapping_write` sets the render width, normalizes a long text sample, writes it at indent 0 and 4, writes a sample link, writes more text, strips link escape control bytes from the output, asserts every line is within width, and compares exact text to `WRAPPED`. `test_output` parses `INPUT`, renders it into a buffer, then either blesses `output.stdout` when `RUSTC_BLESS` is set or compares the buffer to the checked-in golden file and prints the actual bytes before panicking on mismatch.

## Dependencies
The tests depend on private renderer state and functions from `term.rs`, `MdStream::parse_str`, standard filesystem I/O, stdout writing for mismatch diagnostics, and `CARGO_MANIFEST_DIR` to locate the golden output.

## Integration points
These tests cover the end-to-end parse-and-render markdown path used by terminal help output. The blessing behavior integrates with rustc's test update workflow.

## Risks
Golden output is sensitive to styling, wrapping width, parser normalization, and any changes in ANSI escape emission. The test strips link escapes for wrapping comparison but not for the golden output, so terminal escape changes can still affect snapshots. Environment-controlled blessing must be used carefully to avoid accepting unintended formatting changes.

## Test/build signals
The two tests provide high-value signal for line wrapping, indentation, link handling, and full markdown output stability. A mismatch in `test_output` prints the generated output bytes to help update or debug the golden file.
