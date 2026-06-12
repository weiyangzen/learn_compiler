# Research: sources/rust/src/tools/miri/etc/rust_analyzer_vscode.json

## Purpose
This VS Code rust-analyzer settings file configures Miri development with linked subcrates and local `./miri` check commands.

## Important APIs/Data Structures
Important keys are `rust-analyzer.rustc.source`, `rust-analyzer.linkedProjects`, `rust-analyzer.check.invocationStrategy`, `rust-analyzer.check.overrideCommand`, `rust-analyzer.cargo.extraEnv`, and `rust-analyzer.cargo.buildScripts.overrideCommand`.

## Control Flow
VS Code passes the settings to rust-analyzer. Rust-analyzer links the four manifests, invokes `./miri clippy` for checks, and invokes `./miri check -Zunstable-options --compile-time-deps` for build scripts.

## Dependencies
It depends on VS Code rust-analyzer schema support, the local `./miri` script, and JSON-with-comments support in VS Code settings.

## Integration Points
It connects editor diagnostics to the same Miri-specific wrapper paths used by CI and local scripts.

## Risks
Because the file contains comments, it is suitable for VS Code JSONC settings but not strict JSON parsers. Override-command drift can break editor diagnostics.

## Test/Build Signals
Rust-analyzer should load all linked projects and show diagnostics from the override commands.
