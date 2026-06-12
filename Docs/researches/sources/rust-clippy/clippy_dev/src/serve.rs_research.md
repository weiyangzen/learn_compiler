# Research: sources/rust-clippy/clippy_dev/src/serve.rs

## Purpose
This file serves Clippy's generated lint documentation site locally and refreshes metadata when source inputs change.

## Important APIs/data structures
The public API is `run(port, lint) -> !`. Helpers include `mtime`, `is_metadata_outdated`, and `log_err_and_continue`. Platform constant `PYTHON` selects `python3` or `python`.

## Control flow
`run` builds an initial URL, tracks the last update time of `util/gh-pages/index.html`, repeatedly checks whether metadata inputs are newer, runs `cargo collect-metadata` if needed, starts `python -m http.server` once in `util/gh-pages`, opens the browser, and sleeps between checks forever.

## Dependencies
It depends on Cargo, Python's standard HTTP server, `opener`, `walkdir`, filesystem mtimes, and documentation files under `util/gh-pages`.

## Integration points
`main.rs` exposes it as `Serve { port, lint }`. It watches `clippy_lints*` crates, `clippy_config`, the site template, and compile-test metadata inputs.

## Risks
The command is intentionally non-terminating. IO errors are logged and ignored in metadata freshness checks, which favors serving stale data over failing.

## Test/build signals
Signals are successful `cargo collect-metadata`, a running HTTP server, and the browser opening `http://localhost:<port>` or a lint anchor.
