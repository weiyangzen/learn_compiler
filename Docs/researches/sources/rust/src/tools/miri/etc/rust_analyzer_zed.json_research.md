# Research: sources/rust/src/tools/miri/etc/rust_analyzer_zed.json

## Purpose
This Zed editor configuration initializes rust-analyzer for Miri with explicit linked projects and Miri-specific override commands.

## Important APIs/Data Structures
The nested `lsp.rust-analyzer.initialization_options` object contains `rustc.source`, `linkedProjects`, `check`, `cargo.extraEnv`, and `cargo.buildScripts` settings.

## Control Flow
Zed passes initialization options to rust-analyzer. The analyzer discovers rustc, links Miri-related manifests, runs `./miri clippy` for checks, and uses `./miri check -Zunstable-options --compile-time-deps` for build scripts/proc macros.

## Dependencies
It depends on Zed's LSP configuration shape, rust-analyzer support for these initialization options, and the local `./miri` script.

## Integration Points
The linked projects mirror Helix and VS Code configs: main Miri, cargo-miri, genmc-sys, and miri-script.

## Risks
The file includes comments, so it assumes Zed accepts JSONC-like configuration. Any change in Zed or rust-analyzer option names can break integration.

## Test/Build Signals
Opening the Miri tree in Zed should initialize rust-analyzer and produce JSON diagnostics through the override commands.
