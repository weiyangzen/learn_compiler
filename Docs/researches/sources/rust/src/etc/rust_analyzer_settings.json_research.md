# Research: sources/rust/src/etc/rust_analyzer_settings.json

## Purpose
This JSON settings file configures rust-analyzer for VS Code or compatible clients when working on the Rust compiler repository. It routes checks through bootstrap and uses a dedicated analyzer build directory.

## Important APIs/data structures
Important settings include `rust-analyzer.linkedProjects`, `rust-analyzer.check.overrideCommand`, `rust-analyzer.rustfmt.overrideCommand`, `rust-analyzer.procMacro.server`, `rust-analyzer.cargo.buildScripts.overrideCommand`, `rust-analyzer.server.extraEnv`, and `files.associations`.

## Control flow
The editor passes these settings to rust-analyzer. Normal checks run `python3 x.py check --json-output --build-dir build-rust-analyzer`; build scripts add `--compile-time-deps`. rust-analyzer uses `./library` as sysroot source, enables build scripts and proc macros, and calls the bootstrap-built rustfmt with edition 2024.

## Dependencies
The file depends on rust-analyzer-compatible editor settings, Python 3, `x.py`, bootstrap-built rustfmt, stage0 proc-macro server, stage0 `rustc` and `cargo`, and the Rust repository's linked Cargo project layout.

## Integration points
This is the general editor settings variant of the rust-analyzer configuration, complementing the Emacs, Helix, and Zed files. It integrates LSP diagnostics, formatting, proc macros, build scripts, and file association for compiler-generated Rust-like files.

## Risks
The file contains comments, so it is JSONC-style rather than strict JSON. Tools that require strict JSON will reject it. The config assumes `${workspaceFolder}` points at the compiler checkout root and that bootstrap artifacts already exist.

## Test/build signals
A working setup shows rust-analyzer diagnostics sourced from `x.py`, formatting through `${workspaceFolder}/build/host/rustfmt/bin/rustfmt`, and proc macro loading from the stage0 libexec directory. The comments identify `x fmt --check` as a setup command for required artifacts.
