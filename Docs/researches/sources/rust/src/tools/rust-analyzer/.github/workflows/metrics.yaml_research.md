# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/metrics.yaml

## Purpose
This workflow collects rust-analyzer performance/build metrics on pushes to master and publishes combined metrics to a separate repository.

## Important APIs/Data Structures
Jobs are `build_metrics`, matrixed `other_metrics`, and `generate_final_metrics`. Artifacts are named with `${{ github.sha }}` and include build, self, ripgrep, webrender, diesel, and hyper JSON files.

## Control Flow
The build job installs beta Rust, checks out, caches Cargo, runs `cargo xtask metrics build`, uploads `target/build.json`, and caches target. Matrix jobs restore target and run `cargo xtask metrics <name>`. Final job downloads all artifacts, clones `rust-analyzer/metrics.git` with an SSH deploy key, merges JSON with `jq -s`, commits, and pushes.

## Dependencies
It depends on beta Rust, cargo caches, GitHub artifact actions, `jq`, SSH deploy key secret `METRICS_DEPLOY_KEY`, and the external metrics repository.

## Integration Points
It feeds rust-analyzer's metrics history and dashboard/repository.

## Risks
Pushing to an external repo from CI depends on SSH key validity and network availability. Cache keys by SHA limit reuse. JSON merge ordering must match expected metrics schema.

## Test/Build Signals
Success produces uploaded JSON artifacts and a pushed commit with message `📈` to the metrics repo.
