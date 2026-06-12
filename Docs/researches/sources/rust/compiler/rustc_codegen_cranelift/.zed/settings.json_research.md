# Research: sources/rust/compiler/rustc_codegen_cranelift/.zed/settings.json

## Purpose
This Zed editor settings file mirrors the repository's rust-analyzer configuration for users working on `rustc_codegen_cranelift` in Zed.

## Important APIs/data structures
The settings enable format-on-save and configure the `rust-analyzer` LSP initialization options. They disable unresolved extern crate and macro-call diagnostics, set rustc source discovery, enforce crate-prefixed module imports, enable `unstable-features`, and list linked projects plus mini-core example crates.

## Control flow
There is no runtime control flow. Zed reads these settings and passes nested initialization options to rust-analyzer when starting the LSP for the workspace.

## Dependencies
It depends on Zed's settings schema, rust-analyzer, local Cargo manifests, `./build/stdlib/library`, and example source files in `./example`.

## Integration points
The file aligns Zed's analysis behavior with the repository's nonstandard sysroot and example layout. It provides comparable behavior to the VS Code settings while using Zed's `lsp` configuration shape.

## Risks
The mini-core example crates are configured with edition `2015`, while the VS Code settings use edition `2024`; this discrepancy can produce different analysis results between editors. Like the VS Code file, comments mean it is editor-settings JSON rather than strict JSON.

## Test/build signals
Signals are editor-level: Zed should start rust-analyzer with these options, load linked projects, suppress expected diagnostics, and format on save. This configuration is not used by CI or the compiler build.
