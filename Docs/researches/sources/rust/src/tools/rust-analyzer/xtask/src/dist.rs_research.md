# Research: sources/rust/src/tools/rust-analyzer/xtask/src/dist.rs

## Purpose
This file builds rust-analyzer distribution artifacts for the language server and VS Code extension bundle.

## Important APIs/Data Structures
`flags::Dist::run` is the entry point. `Target` stores target triple, libc suffix, server path, symbol path, and artifact name. `Patch` edits package JSON for client distribution. Helpers include `dist_server`, `dist_client`, `build_command`, `gzip`, and `zip`.

## Control Flow
`run` detects stable vs nightly from `GITHUB_REF`, clears `dist`, detects the target, builds the server with allocator/PGO/profile options, optionally patches and prepares the VS Code client, and archives the server as `.gz` or `.zip`. `dist_server` configures release env vars, optionally gathers PGO profile, runs cargo or zigbuild, and writes the compressed artifact.

## Dependencies
It depends on `xshell`, `flate2`, `zip`, `time`, `anyhow`, target detection utility, flags, PGO helpers, filesystem and I/O APIs.

## Integration Points
Release automation calls this to produce standalone server artifacts and extension bundles. It shares allocator and PGO options with install/build paths.

## Risks
Cross-compilation, zigbuild, PGO, allocator features, and platform symbol files all add environment sensitivity. `Patch::drop` no longer restores package JSON, so callers must manage worktree state. Windows artifacts include PDBs when available.

## Test/Build Signals
Practical validation is running `cargo xtask dist` for target environments and inspecting `dist/`. Build failures usually come from toolchain, target, PGO, or packaging prerequisites.
