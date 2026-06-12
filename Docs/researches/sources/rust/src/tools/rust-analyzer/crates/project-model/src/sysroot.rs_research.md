# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/sysroot.rs

## Purpose
This file discovers the Rust toolchain sysroot, locates standard library source code, loads the sysroot source workspace, and provides tool command selection tied to the discovered sysroot.

## Important APIs and Data Structures
- `Sysroot` stores optional sysroot root, optional rust library source root, loaded `RustLibSrcWorkspace`, and accumulated discovery error text.
- `RustLibSrcWorkspace` can be a Cargo `Workspace`, custom `Json`, `Stitched` fallback, or `Empty`.
- `Sysroot::discover`, `discover_with_src_override`, `discover_rust_lib_src_dir`, `new`, and `empty` construct sysroot states.
- `tool`, `tool_path`, and `discover_proc_macro_srv` locate toolchain binaries or proc-macro server binaries.
- `load_workspace`, `set_workspace`, and `load_library_via_cargo` populate stdlib source workspace data.
- `stitched` contains a fallback hand-stitched sysroot crate list and dependencies.

## Control Flow
Discovery runs `rustc --print sysroot`, then tries `RUST_SRC_PATH`, then `lib/rustlib/src/rust/library`, and finally attempts `rustup component add rust-src` before reporting an error. Assembly stores successful paths and concatenates errors. Loading with Cargo metadata first checks for `library/Cargo.toml`; if present, it invokes `FetchMetadata`, patches `rustc-std-workspace-*` fake crates to real `core`, `alloc`, and `std`, removes fake packages, and wraps the result as a sysroot `CargoWorkspace`. If Cargo metadata is unavailable, it stitches known sysroot crates by scanning known source paths and adding key dependencies. JSON config clones the provided project JSON.

`set_workspace` stores the loaded workspace and verifies that a `core` library exists, adding a helpful error if it does not. `tool` prefers a direct sysroot `rustc` binary for rustc and otherwise uses rustup proxies with `RUSTUP_TOOLCHAIN` set to the sysroot path when not already configured.

## Dependencies
The file depends on filesystem/process APIs, `anyhow`, `base_db::Env`, `paths`, `itertools`, `rustc_hash`, `stdx::format_to`, `toolchain`, `CargoWorkspace`, `ProjectJson`, `RustSourceWorkspaceConfig`, `FetchMetadata`, `ManifestPath`, and `utf8_stdout`.

## Integration Points
Sysroot data feeds crate graph construction for standard library crates. Toolchain query files call `Sysroot::tool`. Build-dependency discovery calls into sysroot tooling. `discover_proc_macro_srv` integrates with proc-macro server discovery in installed toolchains.

## Risks
Discovery invokes external tools and can be slow or mutate toolchain state by adding `rust-src`. `RUST_SRC_PATH` can point to invalid sources. Stitched fallback is a compatibility workaround with hard-coded crate names and dependencies, so it may lag stdlib layout changes. Cargo metadata patching assumes fake crate naming conventions. `set_workspace` treats missing `core` as a sysroot error.

## Test and Build Signals
`smoke_test_real_sysroot_cargo` in `src/tests.rs` discovers the real sysroot, loads it through Cargo metadata, and ensures a workspace is produced. Runtime signals include sysroot errors, metadata errors, package counts, and display strings for loaded sysroot workspace kind.
