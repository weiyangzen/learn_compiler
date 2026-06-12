# Research: sources/rust/src/tools/compiletest/src/runtest/js_doc.rs

## Purpose
This module runs rustdoc JavaScript search tests. It first generates HTML documentation, then invokes the rustdoc-js Node.js tester against the paired `.js` test file.

## Important APIs/Data Structures
- `TestCx::run_rustdoc_js_test` is the mode entry point.
- It uses `DocKind::Html` with the shared `document` helper.
- The crate name passed to the tester is derived from the Rust test file stem with dashes converted to underscores.

## Control Flow
If Node.js is configured, the runner documents the test into the output directory, then runs `src/tools/rustdoc-js/tester.js` with `--doc-folder`, `--crate-name`, `--test-file`, and `--revision`. A nonzero tester status is fatal. If Node.js is missing, the test fails immediately.

## Dependencies
The file depends on `std::process::Command` and shared `DocKind`/`TestCx`. External dependencies are rustdoc and Node.js.

## Integration Points
It is dispatched by `TestMode::RustdocJs`. Documentation generation is shared with other rustdoc modes, including auxiliary docs, compile flags, doc flags, and rustdoc path setup.

## Risks
- Missing Node.js is fatal rather than a local skip.
- The `.js` test path is inferred by replacing the Rust file extension; mismatches in fixture naming break the tester.
- Search output can be affected by rustdoc HTML/search-index changes.

## Test/Build Signals
Passing tests require successful rustdoc HTML generation and a successful Node.js tester exit. Failure output is captured through `run_command_to_procres`.
