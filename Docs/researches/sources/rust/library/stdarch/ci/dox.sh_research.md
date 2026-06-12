# Research: sources/rust/library/stdarch/ci/dox.sh

## Purpose
This script builds and documents `core_arch` for a curated list of target triples with rustdoc warnings denied.

## Important APIs/Data Structures
- Environment: `RUSTDOCFLAGS="-D warnings"`, optional `CI`, `CARGO_UNSTABLE_BUILD_STD`, and `RUSTFLAGS`.
- Function: `dox <target>` performs target setup, target clean, optional AMDGPU std/core configuration, build, and doc generation.
- Default target list includes x86, ARM, AArch64, PowerPC, LoongArch, wasm, NVPTX, and AMDGCN targets.

## Control Flow
The script defines `dox`, then either runs it for all default targets when no argument is provided or for a single requested target. In CI it attempts `rustup target add` for each target. AMDGCN receives `rust-src`, `CARGO_UNSTABLE_BUILD_STD=core`, and a GPU `target-cpu` flag before build/doc commands.

## Dependencies
It depends on Bash, rustup, nightly cargo/rustdoc, target support, and `crates/core_arch/Cargo.toml`. AMDGCN documentation depends on `rust-src` and target CPU support.

## Integration Points
The `docs` job in `main.yml` calls this script with `CI=1`. It validates that public intrinsic documentation builds across representative architecture targets.

## Risks
Documentation warnings are hard failures, so doc lint changes can break CI. `cargo clean --target` increases runtime but avoids stale target artifacts. AMDGCN target flags are specialized and can become stale with backend changes.

## Test/Build Signals
Passing this script means `core_arch` builds and `cargo doc` succeeds for every selected target with rustdoc warnings denied. It does not run tests.
