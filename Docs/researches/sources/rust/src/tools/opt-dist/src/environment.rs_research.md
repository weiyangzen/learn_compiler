# Research: sources/rust/src/tools/opt-dist/src/environment.rs

## Purpose
This module defines the opt-dist environment model and derived paths/settings for bootstrap, artifacts, PGO, and BOLT.

## Important APIs/data structures
Important APIs/data structures include `Environment`, `derive_builder::Builder`, host/build/artifact path accessors, `use_bolt`, `supports_shared_llvm`, skipped-test flags, and executable extension helpers. File-local definitions include `Environment`, `host_tuple`, `python_binary`, `checkout_path`, `build_root`, `build_artifacts`, `artifact_dir`, `cargo_stage_0`, `rustc_stage_0`, `rustc_stage_2`, `prebuilt_rustc_perf`, `rustc_perf_dir`, `host_llvm_dir`, `use_bolt`, `supports_shared_llvm`, `skipped_tests`, `benchmark_cargo_config`, `run_tests`, and others.

## Control flow
Control flow is tool-oriented: public helpers such as `Environment`, `host_tuple`, `python_binary`, `checkout_path`, `build_root`, `build_artifacts`, `artifact_dir`, `cargo_stage_0`, `rustc_stage_0`, `rustc_stage_2`, `prebuilt_rustc_perf`, `rustc_perf_dir` build paths/options or execute commands, with callers composing them into larger build steps.

## Dependencies
Direct dependencies include `use camino::Utf8PathBuf;`, `use derive_builder::Builder;`.

## Integration points
Integration point is the optimized distribution build pipeline, especially bootstrap, PGO, BOLT, metrics, and artifact handling.

## Risks
Key risks: command construction and filesystem paths affect real build artifacts, so quoting, working directories, and backups are critical.

## Test/build signals
Build signal is successful compilation of the owning Rust crate/tool and successful execution of its focused unit or integration paths where present.
