# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/utils.rs

## Purpose

`utils.rs` provides shared process, cargo, filesystem, compiler, cross-target, and GitHub Actions log-group utilities for the cg_clif build system.

## Important APIs/Data Structures

Important data structures are `Compiler`, `CargoProject`, and `LogGroup`. Important functions/methods include `Compiler::set_cross_linker_and_runner`, `run_with_runner`, `CargoProject::{new, source_dir, manifest_path, target_dir, build, test, run, clean}`, `try_hard_link`, `spawn_and_wait`, `ensure_empty_dir`, and `copy_dir_recursively`.

## Control Flow

Cargo project methods construct locked/frozen cargo commands with explicit target dirs, rustc/rustdoc paths, encoded rustflags, and optional target runners. Utility functions spawn commands with fail-fast exits, clear directories, recursively copy trees, and bracket logs in GitHub Actions groups.

## Dependencies

Dependencies include `Dirs`, `RelPath`, shared rustflag encoding, standard filesystem/process APIs, target linker/runner programs for supported cross triples, and environment variables such as `GITHUB_ACTIONS`.

## Integration Points

This module is used by almost every build-system component: backend build, sysroot build, tests, benchmarks, ABI Cafe, and preparation.

## Risks

Risks include destructive directory clearing, process exits that stop the whole build, hard-link fallback semantics, no shell escaping because commands are direct except where callers build shell strings, and cross-target configuration limited to a few hard-coded triples.

## Test/Build Signals

Signals are cargo commands receiving explicit paths and flags, cross-target tests using expected runners, clean build directories, correct GitHub Actions grouping, and fail-fast diagnostics on failed subprocesses.
