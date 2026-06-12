# Research: sources/rust/src/etc/rust_analyzer_zed.json

## Purpose
This Zed editor configuration initializes rust-analyzer for the Rust compiler repository. It mirrors the shared rust-analyzer strategy: linked projects, bootstrap-driven checks, proc macros, and a separate analyzer build directory.

## Important APIs/data structures
The config lives under `lsp.rust-analyzer.initialization_options`. It defines `linkedProjects`, `check`, `rustfmt`, `procMacro`, `rustc`, `cargo`, `cargo.buildScripts`, and `server.extraEnv`. The `file_types` section maps `fixed`, `pp`, and `mir` extensions to Rust.

## Control flow
Zed passes the initialization options to rust-analyzer on LSP startup. rust-analyzer invokes `python3 x.py check` for diagnostics, a compile-time dependency variant for build scripts, the stage0 proc-macro server for macro expansion, and the bootstrap rustfmt for formatting.

## Dependencies
It depends on Zed's LSP settings format, rust-analyzer, Python 3, `x.py`, bootstrap build outputs under `build/host`, `build-rust-analyzer`, and the Rust workspace project structure.

## Integration points
The file integrates Zed with the Rust compiler's bootstrap build rather than plain Cargo. It also keeps Rust syntax and LSP handling active for compiler intermediate or expected-output extensions.

## Risks
Relative paths assume Zed starts rust-analyzer with the repository root as working directory. Like the other editor configs, missing rustfmt or proc-macro artifacts cause partial editor functionality. The file is JSONC-style because of comments, so strict JSON parsers may reject it.

## Test/build signals
Validation is Zed opening a Rust compiler file and receiving diagnostics from `x.py check`, successful proc macro expansion, and rustfmt execution using edition 2024. The documented setup signal is that `x fmt --check` can populate formatter/proc-macro support files.
