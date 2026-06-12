# Research: sources/rust/src/tools/rust-analyzer/Cargo.toml

## Purpose
The root manifest defines the rust-analyzer Cargo workspace, shared package metadata, build profiles, centralized dependency versions, optional patch points, and workspace-wide lint policy.

## Important APIs/Data Structures
Key sections are `[workspace]`, `[workspace.package]`, `[profile.dev]`, `[profile.dev.package]`, `[profile.release]`, `[profile.dev-rel]`, `[patch.'crates-io']`, `[workspace.dependencies]`, `[workspace.lints.rust]`, and `[workspace.lints.clippy]`. Workspace members include `xtask/`, `lib/*`, `lib/ungrammar/ungrammar2json`, and `crates/*`.

## Control Flow
Cargo starts from this manifest to discover member crates and resolve shared dependencies. Member manifests refer to dependencies using `.workspace = true`, inheriting versions or paths from `[workspace.dependencies]`. Profiles tune debug info and selected dependency optimization levels.

## Dependencies
The manifest centralizes local crates like `base-db`, `cfg`, `hir-def`, `hir-expand`, `syntax`, `vfs`, and `edition`, plus external crates including `salsa`, `rustc-hash`, `dashmap`, `rowan`, `serde`, `tracing`, and `ra-ap-rustc_*`.

## Integration Points
VS Code tasks build package `rust-analyzer` through this workspace. Member crate manifests rely on workspace package metadata, lints, and dependencies. CI must stay aligned with the `unexpected_cfgs` comment and lint policy.

## Risks
Changing workspace dependency versions affects many crates at once. Profile tweaks can hide performance or debugging tradeoffs. The `dashmap` and `hashbrown` pins are deliberate because of unstable/raw API compatibility; loosening them can break downstream assumptions.

## Test/Build Signals
Signals include successful `cargo metadata`, `cargo build --package rust-analyzer`, crate tests, and clippy under workspace lint settings. Resolver version `2` and Rust version `1.95` are important compatibility gates.
