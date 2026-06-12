# Research: sources/rust/src/tools/clippy/clippy_dev/src/serve.rs

## Purpose
This file hosts Clippy's generated lint documentation locally and refreshes metadata when relevant source files change.

## Important APIs/Data Structures
`run(port, lint)` is the public entry point and never returns. It computes an initial URL, starts Python's `http.server` in `util/gh-pages`, opens a browser, and polls for metadata staleness. Helper functions are `log_err_and_continue`, `mtime`, and `is_metadata_outdated`.

## Control Flow
`run` records the modification time of `util/gh-pages/index.html`. In a loop, it checks whether templates, compile-test code, `clippy_config`, or lint crate files are newer. If so, it invokes `cargo collect-metadata`. The web server is spawned only once; subsequent loop iterations only handle refresh detection and sleep throttling.

## Dependencies
It depends on local `cargo_cmd` and `expect_action`, `opener`, `walkdir`, `std::process::Command`, filesystem metadata APIs, threading, and platform-specific Python executable naming.

## Integration Points
This command integrates generated metadata, `util/gh-pages`, and developer browser workflows. It assumes the current working directory is the Clippy repository root.

## Risks
It intentionally ignores many I/O and metadata-refresh failures to keep serving stale docs. The server child runs in a spawned thread while the main loop never exits. Staleness detection uses modification times and can miss clock-skew or generated-file edge cases.

## Test/Build Signals
Compiling `clippy_dev` verifies API compatibility. Practical validation is manual or integration-style: touch a lint file, confirm `cargo collect-metadata` runs, and confirm the server serves `util/gh-pages` on the requested port.
