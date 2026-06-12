# Research: sources/rust/src/tools/rust-analyzer/xtask/src/install.rs

## Purpose
This file installs the rust-analyzer server, proc-macro server, and/or VS Code extension from source.

## Important APIs/Data Structures
`flags::Install::run` dispatches install operations. `ClientOpt`, `ServerOpt`, and `ProcMacroServerOpt` represent resolved options. `VS_CODES` lists candidate editor binaries. `ServerOpt::to_features` translates allocator/assert options into cargo feature flags.

## Control Flow
On macOS, `fix_path_for_mac` appends common VS Code app binary paths to `PATH`. `install_client` builds the extension with npm, finds a code binary, installs `rust-analyzer.vsix`, and verifies the extension list. `install_server` runs `cargo install`, optionally performing PGO training first. `install_proc_macro_server` installs the proc-macro server with nightly or bootstrap settings.

## Dependencies
It depends on `anyhow`, `xshell`, environment/path APIs, flags, PGO helpers, and target detection.

## Integration Points
Called from `main.rs` for `cargo xtask install`. It shares option derivation with `flags.rs` and PGO behavior with `pgo.rs`.

## Risks
Requires external tools: npm, VS Code CLI, cargo, and sometimes nightly. Platform-specific command invocation differs between Unix and Windows. PGO mode adds extra build/training complexity.

## Test/Build Signals
Manual validation is `cargo xtask install` with selected flags. Failures usually indicate missing npm/code binary, toolchain issues, or cargo install errors.
