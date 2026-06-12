# Research: sources/rust/src/ci/citool/src/main.rs

## Purpose

This is the citool CLI entry point. It wires subcommands for job matrix generation, local CI job execution, metrics postprocessing/upload, post-merge reports, and test dashboard generation.

## Important APIs and Data Structures

Important types and functions are `GitHubContext`, `Args`, `JobType`, constants `CI_DIRECTORY`, `DOCKER_DIRECTORY`, `JOBS_YML_PATH`, `load_github_ctx`, `yaml_map_to_json`, `run_workflow_locally`, `upload_ci_metrics`, `postprocess_metrics`, `post_merge_report`, and `main`.

## Control Flow

`main` parses clap arguments, loads `jobs.yml` when needed, and dispatches to subcommand handlers. Matrix generation reads GitHub env vars and channel, then calls `jobs::calculate_job_matrix`. Local runs find a Linux job, construct env vars, initialize the LLVM submodule, and invoke `src/ci/docker/run.sh`. Metrics commands load/download metrics, compare parent/current data, upload average CPU usage to Datadog, or render dashboard output.

## Dependencies

It depends on citool modules (`analysis`, `cpu_usage`, `datadog`, `github`, `jobs`, `metrics`, `test_dashboard`, `utils`), `clap`, `serde_yaml`, `anyhow`, Docker scripts, GitHub Actions environment variables, the CI channel file, and the repository's jobs YAML.

## Integration Points

GitHub Actions workflows call `calculate-job-matrix`; developers use `run-local`; post-build jobs call metrics commands; post-merge automation uses reports and dashboard generation. This file is the top-level integration point for the citool crate.

## Risks

Subcommand behavior is sensitive to environment variables and path constants derived from `CARGO_MANIFEST_DIR`. Local execution only supports Linux Docker jobs. Metrics downloads may be absent for PR jobs. Incorrect run-type detection can schedule the wrong CI matrix.

## Test and Build Signals

Signals include snapshot tests for matrix output, successful local Docker command construction, metrics postprocessing on real `metrics.json`, Datadog upload success when credentials exist, and generated dashboard files under the requested output directory.
