# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/build_dependencies.rs

## Purpose
This file invokes Cargo to build compile-time dependencies, runs build scripts, captures build-script outputs, and discovers proc-macro dynamic library paths for rust-analyzer workspaces.

## Important APIs and Data Structures
- `WorkspaceBuildScripts` stores per-package `BuildScriptOutput` in an `ArenaMap<Package, _>` plus an optional error string.
- `ProcMacroDylibPath` distinguishes a found path, missing dylib, non-proc-macro package, and not-yet-built state.
- `BuildScriptOutput` stores build-script cfgs, env vars, `OUT_DIR`, and proc-macro dylib status.
- `run_for_workspace` builds one workspace, `run_once` handles the `InvocationStrategy::Once` multi-workspace case, and `rustc_crates` discovers rustc proc-macro dylibs from `target-libdir`.
- `build_command` constructs the Cargo or custom command used for build-script/proc-macro discovery.

## Control Flow
For normal workspace execution, `run_for_workspace` computes allowed features from the workspace, builds the command, and delegates to `run_per_ws`. `run_per_ws` maps package IDs to arena indices and calls `run_command`. `run_command` streams JSON lines from Cargo, deserializes each as `cargo_metadata::Message`, records build-script cfg/env/out-dir from `BuildScriptExecuted`, records proc-macro dylib filenames from `CompilerArtifact`, and accumulates rendered diagnostics or stderr on failure.

`run_once` executes a single configured command for several workspaces, maps package IDs across workspaces, duplicates outputs for ID collisions, and applies the same error to all returned script maps. `build_command` chooses a custom command if configured; otherwise it builds `cargo check --quiet --workspace --message-format=json` with manifest, target dir, target tuple, feature flags, lockfile-copy handling, cargo-script support, compile-time-deps support on newer toolchains, optional `RUSTC_WRAPPER`, and unstable-option gating.

## Dependencies
The file depends on `cargo_metadata::Message` and package IDs, `cfg::CfgAtom`, `base_db::Env`, `stdx::process::spawn_with_streaming_output`, `toolchain::Tool`, `CargoWorkspace`, `CargoConfig`, `Sysroot`, lockfile helpers from `cargo_config_file`, and `utf8_stdout`.

## Integration Points
The outputs are consumed by `ProjectWorkspace` lowering to add cfgs, `OUT_DIR`, build-script env, and proc-macro paths to crate graph data. `rustc_crates` integrates sysroot/rustc proc macros by querying `--print target-libdir`. The command builder reflects user cargo configuration from `CargoConfig`.

## Risks
The code depends on Cargo JSON message format and package IDs remaining stable enough between metadata and check. Custom commands must emit compatible Cargo JSON. Feature filtering uses workspace feature names and may drop requested features not known from metadata. Lockfile-copy behavior depends on toolchain version thresholds. Proc-macro dylib detection is extension-based and can miss unusual outputs. Error accumulation is line-oriented and may lose structure.

## Test and Build Signals
No direct unit tests are present here, but project-model crate graph tests exercise default `WorkspaceBuildScripts` and integration expectations. Runtime validation comes from cargo check progress messages, discovered proc-macro paths, populated build-script cfg/env/out-dir values, and nonempty error strings on failing builds.
