# Research: sources/rust/compiler/rustc_codegen_cranelift/.vscode/settings.json

## Purpose
This VS Code settings file configures editor formatting and rust-analyzer behavior for the `rustc_codegen_cranelift` workspace.

## Important APIs/data structures
The JSON settings enable `editor.formatOnSave`, disable rust-analyzer diagnostics for unresolved extern crates and macro calls, set `rust-analyzer.rustc.source` to `discover`, enforce crate-prefixed module imports, enable the `unstable-features` Cargo feature, and define linked projects including examples with a custom sysroot source.

## Control flow
There is no executable control flow. VS Code and rust-analyzer load these settings when the workspace is opened and use them to configure analysis, formatting, import generation, features, and manually linked mini-core example crates.

## Dependencies
It depends on VS Code, rust-analyzer, local `Cargo.toml` files, `build_system/Cargo.toml`, and generated or prepared sysroot sources under `./build/stdlib/library`.

## Integration points
The settings make editor analysis line up with cg_clif's custom build layout and examples. Disabled diagnostics account for rustc-source discovery being expensive or unavailable.

## Risks
The file includes JSON-with-comments/trailing-comma syntax accepted by VS Code settings but not by strict JSON parsers. The example crate editions are set to 2024 here, which differs from the Zed settings file. Paths assume the workspace is opened at the cg_clif root.

## Test/build signals
Signals are editor-level: rust-analyzer loads linked projects, imports are grouped as expected, formatting runs on save, and unresolved rustc-source diagnostics are suppressed. This file does not affect CI builds directly.
