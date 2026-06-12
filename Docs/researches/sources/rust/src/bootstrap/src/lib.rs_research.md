# Research: sources/rust/src/bootstrap/src/lib.rs

## Purpose
`lib.rs` is the bootstrap crate entry point and central state holder for Rust's build system. It wires `core` and `utils`, re-exports public bootstrap configuration and helper types, defines key build concepts such as `Build`, `Compiler`, `Mode`, `DependencyType`, `CodegenBackendKind`, `TestTarget`, `FileType`, and orchestrates initialization and execution of the build graph.

## Important APIs and Data Structures
`Build` owns parsed `Config`, filesystem roots, version and git metadata, target/host lists, snapshot tool paths, native compiler maps, Cargo metadata for in-tree crates, sudo/local rebuild state, optional metrics, and optional step graph state. `Build::new` constructs this state, probes the stage0 toolchain, fills native compilers, performs sanity and metadata setup when appropriate, and creates the stable `build/host` symlink. `Build::build` runs job setup, special-cases hardcoded subcommands, performs a dry-run self-check before the real execution, reports delayed failures, and persists metrics when enabled.

`Compiler` identifies a compiler by stage and host target while intentionally excluding `forced_compiler` from equality and hashing. `Mode` defines Cargo output modes for std, rustc, codegen, and tool categories. `CodegenBackendKind` models LLVM, Cranelift, GCC, and custom backends and exposes crate-name helpers. `FileType` controls install permissions and split debuginfo handling.

## Control Flow
Initialization flows from `Build::new`: derive paths and version data, validate bootstrap output, detect local rebuild, call `utils::cc_detect::fill_compilers`, optionally run sanity checks, require/update submodules, gather Cargo metadata, then create the host sysroot symlink. Execution flows through `Build::build`: install process/job management, run special subcommands, execute CLI steps in dry-run self-check plus real mode unless the user requested dry-run, then surface delayed failures.

Most remaining methods are service APIs used by build steps: feature selection (`std_features`, `rustc_features`), stage output calculation (`stage_out`, `cargo_out`, `llvm_out`), toolchain paths (`cc`, `cxx`, `ar`, `linker`), target runtime helpers (`runner`, `remote_tested`, `wasi_libdir`), release/version formatting, in-tree crate dependency traversal, stamp-file parsing, filesystem copy/link/install helpers, colored output, and execution-context access.

## Dependencies
This file depends on `core::builder`, `core::config`, `core::metadata`, `core::sanity`, and selected build steps. It uses listed utility modules including `build_stamp`, `channel`, `exec`, `helpers`, `job`, `metrics`, and `step_graph`, plus external crates such as `cc`, `termcolor`, `build_helper`, and platform APIs through `libc` on Unix.

## Integration Points
`Build` is passed into almost every bootstrap operation, either directly or through `Builder`. Native compiler maps populated by `cc_detect` are consumed by linker and C flag helpers here. `GitInfo` from `channel` feeds release strings. `ExecutionContext` from `exec` is exposed via `AsRef` so command helpers can accept either `Build` or config context. Public re-exports make `Config`, `Flags`, `Subcommand`, change-tracker helpers, `PanicTracker`, and `symlink_dir` available to the rest of bootstrap.

## Risks
`Build::new` performs substantial environment probing and filesystem mutation; changes can break dry-run behavior, test shims, submodule handling, or cross-target builds. Stage arithmetic in `stage_out`, `force_use_stage1`, and `force_use_stage2` is easy to get subtly wrong. File copy/link helpers must preserve permissions, symlinks, split debuginfo, and timestamps across platforms. Compiler/linker selection depends on many target string checks, so new targets can accidentally inherit incorrect behavior.

## Test and Build Signals
There are no inline unit tests in this file, but many utilities it calls have local tests. Build-time signals include the dry-run self-check in `Build::build`, sanity checks, Cargo metadata loading, compiler probing output under verbosity, delayed command failure reporting, optional metrics persistence, and optional tracing/step graph output. Failures here usually appear early as missing toolchain files, missing submodules, invalid target compiler maps, or command execution failures.
