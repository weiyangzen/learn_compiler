# Research: sources/rust/compiler/rustc_codegen_cranelift/Cargo.lock

## Purpose

`Cargo.lock` pins the standalone `rustc_codegen_cranelift` dependency graph so the backend is built with a reproducible set of Cranelift, object-writing, debug-info, archive, and support crates.

## Important APIs/Data Structures

The important data is Cargo lockfile metadata: format `version = 4`, `[[package]]` entries, crate versions, checksums, sources, and dependency arrays. The lock resolves the top-level `rustc_codegen_cranelift` crate plus crates such as `cranelift-codegen`, `cranelift-frontend`, `cranelift-module`, `cranelift-object`, `target-lexicon`, `gimli`, `object`, `indexmap`, `smallvec`, and optional JIT support dependencies.

## Control Flow

Cargo reads this file during locked or frozen builds, matches each manifest dependency to a concrete package entry, verifies registry checksums, and passes the resolved graph to rustc. There is no runtime control flow in the file, but changes directly affect backend build inputs.

## Dependencies

It depends on the companion `Cargo.toml` for declared requirements and on the crates.io index or local Cargo cache for package contents. It is also consumed by the build-system wrapper when `CargoProject::base_cmd` adds `--locked`.

## Integration Points

The lockfile integrates with `build_system/build_backend.rs`, `clean_all.sh`, `scripts/rustup.sh`, and CI-style frozen builds. It is the dependency contract for the cg_clif dylib that is copied into `dist/lib` and loaded by wrapper scripts.

## Risks

Risks are dependency drift against the checked-in manifest, mismatches between Cranelift component versions, registry yanks, and stale lock entries after toolchain updates. Because the crate uses rustc-private APIs, dependency updates can build successfully yet expose backend behavior changes.

## Test/Build Signals

Build signals are `cargo build --locked --release` for the top-level crate and `./y.sh build --frozen`. Test signals are the build-system suites that compile the backend and run examples, sysroot tests, ABI Cafe, or benchmarks against the locked graph.
