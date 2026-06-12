# Research: sources/rust/src/tools/rust-analyzer/rustfmt.toml

## Purpose
This file configures rustfmt for the rust-analyzer subtree.

## Important APIs/Data Structures
It sets `edition = "2024"`, `reorder_modules = true`, and `use_small_heuristics = "Max"`.

## Control Flow
Rustfmt reads these settings when formatting Rust source under this project. `xtask` code generation also passes this config path when formatting generated Rust.

## Dependencies
The file depends on rustfmt supporting these configuration keys and the 2024 edition.

## Integration Points
`xtask/src/codegen.rs` references this path in `reformat`. Formatting checks and tidy tests depend on this configuration.

## Risks
Changing formatting settings can create broad generated and handwritten source diffs. The 2024 edition setting must match crate editions.

## Test/Build Signals
Signals come from `cargo fmt -- --check`, `smol_str` tidy tests, and `cargo xtask codegen --check` for generated files.
