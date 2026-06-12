# Research: sources/rust/src/ci/citool/src/metrics.rs

## Purpose

This module loads, downloads, caches, and traverses bootstrap metrics JSON for citool analyses and dashboards.

## Important APIs and Data Structures

Important APIs are `get_test_suites`, `load_metrics`, `download_auto_job_metrics`, and `download_job_metrics`. Types include `JobName` and `JobMetrics`. Internal `get_metrics_url` constructs CI artifact URLs, using an `-alt` bucket suffix for alt jobs.

## Control Flow

`get_test_suites` recursively walks `JsonNode` children under each invocation. `load_metrics` reads local JSON into `JsonRoot`. Download helpers first try `.citool-cache/<sha>/<job>.json`, then fetch from `https://ci-artifacts.rust-lang.org/rustc-builds...`, deserialize JSON, best-effort cache it, and assemble parent/current metrics for every auto job.

## Dependencies

It depends on `build_helper::metrics`, `JobDatabase`, filesystem cache access, `serde_json`, `ureq`, Rust CI artifact URL layout, and auto job names.

## Integration Points

Analysis, post-merge reports, and test dashboards all obtain their data through this module. The cache supports repeated local citool invocations without refetching every artifact.

## Risks

Artifact URLs may be missing for new jobs or PR-only jobs. Cache corruption is tolerated by refetching, but stale valid cache data could mislead local analysis. The alt suffix rule is name-based and must match artifact publishing conventions.

## Test and Build Signals

Signals are successful local metrics load, successful downloads for current auto jobs, clear warnings for missing parent metrics, populated `.citool-cache`, and correct test suite traversal counts.
