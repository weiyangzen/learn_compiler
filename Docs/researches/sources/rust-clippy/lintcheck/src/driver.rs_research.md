# Research: sources/rust-clippy/lintcheck/src/driver.rs

## Purpose
Wrapper path used when lintcheck runs in recursive dependency mode.

## Important APIs/Data Structures
Defines `run_clippy` and `drive`, plus protocol use of `DriverInfo`, `serialize_line`, and `deserialize_line`. It strips `--cap-lints allow`, invokes the real `clippy-driver`, streams stderr JSON back to the server, and falls back to rustc when the server says to skip.

## Control Flow
The binary connects to the local server, sends package identity, receives a boolean, and either executes Clippy or delegates to rustc.

## Dependencies
Depends on the lintcheck crate modules plus external crates shown by imports: crate::recursive::{DriverInfo, deserialize_line, serialize_line}, std::io::{self, BufReader, Write}, std::net::TcpStream, std::process::{self, Command, Stdio}, std::{env, mem}. It also interacts with Cargo, rustc/Clippy output, files, or network resources as appropriate to the module.

## Integration Points
Integrated by `lintcheck/src/main.rs` and the `cargo lintcheck` workflow. The module contributes either CLI parsing, source acquisition, Clippy execution, recursive wrapper transport, warning normalization, or report rendering.

## Risks
Risks include unstable diagnostic JSON shape, network or git failures, path-remapping mistakes, race conditions in parallel runs, and clap/config behavior changing in ways that alter default jobs or lint selection.

## Test/Build Signals
Signals include compiling the lintcheck crate, the `lintcheck_test` in `main.rs`, running `cargo lintcheck --crates-toml lintcheck/test_sources.toml`, and comparing generated text/markdown/json logs.
