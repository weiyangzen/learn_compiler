# Research: sources/rust/library/compiler-builtins/.github/workflows/main.yaml

## Purpose

This workflow is the main CI definition for the out-of-tree `compiler-builtins` repository. It validates builds, tests, formatting, static analysis, custom targets, Miri, MSRV, extensive libm checks, and benchmark baselines across a large target matrix.

## Important APIs/Data Structures

The key data structures are GitHub Actions jobs and matrices. `calculate_vars` produces `extensive_matrix` and `may_skip_libm_ci` outputs via `ci/ci-util.py generate-matrix`. The `test` matrix lists OS/target pairs, including Linux, macOS, Windows, embedded Thumb, wasm, PowerPC, s390x, and LoongArch targets. Global environment variables set warning-deny flags, backtraces, and a pinned benchmark Rust toolchain.

## Control Flow

The workflow triggers on pushes to `main` and pull requests, with concurrency cancellation per PR or SHA. It first computes dynamic variables, then runs build/test jobs either locally or through Docker depending on runner/target. Separate jobs run Clippy, zizmor, custom target builds, thumbv6k build, instruction-count benchmarks, Miri, libm MSRV checks, rustfmt, and dynamic extensive tests. The final `success` job uses `jq` over `needs` to fail if any required job failed.

## Dependencies

The workflow depends on pinned third-party actions: `actions/checkout`, `taiki-e/install-action`, `Swatinem/rust-cache`, `actions/cache`, `docker/setup-buildx-action`, `zizmorcore/zizmor-action`, and `actions/upload-artifact`. Repository scripts include `ci/run.sh`, `ci/run-docker.sh`, `ci/update-musl.sh`, `ci/download-compiler-rt.sh`, `ci/install-bench-deps.sh`, `ci/bench-icount.sh`, `ci/miri.sh`, and `ci/run-extensive.sh`.

## Integration Points

This file is the coordination layer for the workspace declared by `Cargo.toml`, the Dockerfiles under `ci/docker`, the libm configuration scripts, compiler-rt reference sources, musl sources, and benchmark infrastructure. It also integrates with branch protection through the explicit `success` job.

## Risks

Risks include stale pinned action SHAs, missing runner capacity for uncommon targets, Docker cache corruption, benchmark toolchain drift, and dynamic matrix mistakes that accidentally skip required extensive tests. The workflow intentionally treats self-hosted riscv64 as non-blocking when enabled, so target coverage must be interpreted with that exception in mind.

## Test/Build Signals

Strong signals are a green `success` job, uploaded benchmark baselines, passing Docker and native target test logs, clean Clippy/rustfmt/zizmor runs, successful custom `target.json` builds with `-Zbuild-std=core`, and Miri completion. Any dependency failure propagates through the final `jq` status check.
