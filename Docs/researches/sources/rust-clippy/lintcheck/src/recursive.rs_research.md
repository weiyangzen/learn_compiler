# Research: sources/rust-clippy/lintcheck/src/recursive.rs

## Purpose
Server side of lintcheck recursive dependency linting.

## Important APIs/Data Structures
Defines `DriverInfo`, JSON line serialization helpers, `process_stream`, and `LintcheckServer`.

## Control Flow
The server accepts wrapper connections, de-duplicates package/version pairs, applies ignore rules, sends a run/skip boolean, parses stderr diagnostic JSON from wrappers, converts them to `ClippyWarning`, and exposes an iterator over collected warnings.

## Dependencies
Depends on the lintcheck crate modules plus external crates shown by imports: crate::ClippyWarning, crate::input::RecursiveOptions, std::collections::HashSet, std::io::{BufRead, BufReader, Read, Write}, std::net::{SocketAddr, TcpListener, TcpStream}, std::sync::{Arc, Mutex}, std::thread, cargo_metadata::diagnostic::Diagnostic. It also interacts with Cargo, rustc/Clippy output, files, or network resources as appropriate to the module.

## Integration Points
Integrated by `lintcheck/src/main.rs` and the `cargo lintcheck` workflow. The module contributes either CLI parsing, source acquisition, Clippy execution, recursive wrapper transport, warning normalization, or report rendering.

## Risks
Risks include unstable diagnostic JSON shape, network or git failures, path-remapping mistakes, race conditions in parallel runs, and clap/config behavior changing in ways that alter default jobs or lint selection.

## Test/Build Signals
Signals include compiling the lintcheck crate, the `lintcheck_test` in `main.rs`, running `cargo lintcheck --crates-toml lintcheck/test_sources.toml`, and comparing generated text/markdown/json logs.
