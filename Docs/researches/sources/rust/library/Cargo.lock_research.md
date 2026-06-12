# Research: sources/rust/library/Cargo.lock

## Purpose
This generated lockfile pins the dependency graph for the Rust standard library workspace. It records exact crate versions, checksums, registry sources, and local workspace package relationships used when building library crates.

## Important APIs and Data Structures
The file is Cargo lock format version 4. Each `[[package]]` entry names a package, version, optional registry source/checksum, and dependencies. Local packages include `alloc`, `core`, `std`, `sysroot`, `test`, `panic_abort`, `panic_unwind`, `proc_macro`, `compiler_builtins`, and workspace shim crates.

Pinned registry dependencies include backtrace/symbolication crates (`addr2line`, `gimli`, `object`, `miniz_oxide`, `rustc-demangle`), platform/runtime crates (`libc`, `windows-sys`, `wasip1`, `wasip2`, `wasip3`, `r-efi`, `fortanix-sgx-abi`, `hermit-abi`, `moto-rt`, `vex-sdk`), and test/build helpers (`rand`, `rand_core`, `rand_xorshift`, `cc`, `shlex`).

## Control Flow
The lockfile has no executable control flow. Cargo reads it to resolve package versions deterministically and to validate registry checksums. Dependency edges determine what Cargo builds for workspace members and their transitive dependencies.

## Dependencies
This file itself depends on Cargo's lockfile parser. It records both path/workspace crates and crates.io registry packages. Several dependencies use `rustc-std-workspace-core`, `rustc-std-workspace-alloc`, or `rustc-std-workspace-std` shims to connect registry crates to the in-tree standard library crates.

## Integration Points
`sources/rust/library/Cargo.toml` is the workspace manifest that corresponds to this lockfile. Bootstrap and Cargo use it when building library artifacts, tests, and sysroot components. Patch entries in the workspace manifest affect how some lockfile package names resolve to local paths.

## Risks
Manual edits are discouraged and can desynchronize resolution or checksums. Updating pinned versions can affect standard-library size, platform support, backtrace behavior, or bootstrap reproducibility. Because this is generated, reports or tooling should treat it as an input artifact rather than a source of handwritten logic.

## Test and Build Signals
Signals include `cargo metadata` or Cargo builds of the library workspace succeeding without lockfile mismatch, checksum errors, or unexpected dependency updates. Reproducibility is checked by regenerating the lockfile and confirming no unintended diff.
