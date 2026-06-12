# Research: sources/rust/src/tools/opt-dist/src/main.rs

## Purpose
This is the command-line entry point for `opt-dist`, the Rust distribution optimization pipeline. It builds rustc-perf, drives staged rustc/LLVM PGO and optional BOLT optimization, assembles final dist artifacts, optionally smoke-tests them, writes timing summaries, and prints final binary sizes.

## Important APIs/Data Structures
`Args`, `SharedArgs`, and `EnvironmentCmd` define the clap interface for local, Linux CI, and Windows CI environments. `is_fast_try_build` interprets `DIST_TRY_BUILD`. `create_environment` maps CLI/environment inputs into an `Environment` via `EnvironmentBuilder`. `execute_pipeline` is the main orchestration API and returns `anyhow::Result<()>`.

## Control Flow
`main` enables backtraces, initializes logging, parses args, prints environment/config context, creates the environment, adds fast-try `--skip` arguments, then times `execute_pipeline`. The pipeline resets artifacts, copies/builds rustc-perf, builds rustc PGO instrumentation, gathers/merges rustc profiles, optionally performs LLVM PGO, optionally instruments and optimizes LLVM/rustc with BOLT, builds final dist artifacts, and runs smoke tests unless fast-try/test-disabled.

## Dependencies
It depends on sibling modules `bolt`, `environment`, `exec`, `metrics`, `tests`, `timer`, `training`, and `utils`, plus `anyhow`, `camino`, `clap`, `env_logger`, and `log`. It invokes bootstrap through `Bootstrap`, rustc-perf through Cargo, and reads CI variables such as `PGO_HOST`, `DIST_TRY_BUILD`, and `GITHUB_STEP_SUMMARY`.

## Integration Points
The file integrates with Rust CI Docker paths (`/checkout`, `/rustroot`), Windows CI checkout layout, bootstrap dist arguments, rustc-perf collector, BOLT tools, generated dist archives, and GitHub Actions summaries. `copy_rustc_perf` and `build_rustc_perf` prepare the benchmark harness consumed by `training.rs`.

## Risks
The pipeline relies on exact artifact paths and hard-link behavior for BOLT-optimized LLVM libraries. Fast-try skipping is broad and can hide failures outside the minimal toolchain. `print_binary_sizes` only runs after the pipeline result is checked, so failures skip final size reporting. Environment path assumptions are CI-specific.

## Test/Build Signals
Successful runs log section timing, write step summaries when configured, verify free disk space, build rustc-perf collector, produce dist artifacts, and optionally execute a smoke subset via `tests::run_tests`. Failures are wrapped with `Optimized build pipeline has failed`.
