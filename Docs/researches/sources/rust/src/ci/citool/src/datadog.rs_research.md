# Research: sources/rust/src/ci/citool/src/datadog.rs

## Purpose

This module uploads a single CI metric point to Datadog using environment-provided API credentials.

## Important APIs and Data Structures

The public API is `upload_datadog_metric(name: &str, value: f64) -> anyhow::Result<()>`. It reads `DATADOG_API_KEY` via `load_env_var` and sends an HTTP request to Datadog.

## Control Flow

Callers provide a metric name and value. The function builds the Datadog payload, authenticates with the API key, performs the request, and returns an error if the environment or upload fails.

## Dependencies

It depends on citool `utils::load_env_var`, `ureq`/HTTP behavior, Datadog API availability, and the `DATADOG_API_KEY` environment variable.

## Integration Points

`main::upload_ci_metrics` uses this to publish average CPU usage from CI jobs. It is the only citool boundary to Datadog.

## Risks

Missing credentials, network failures, API contract changes, or invalid numeric values can fail the upload. Since this runs in CI, error context should remain clear enough to distinguish credential issues from malformed metrics.

## Test and Build Signals

Signals are successful `upload-build-metrics` runs in CI, Datadog receiving the expected metric name/value, and useful errors when `DATADOG_API_KEY` is missing.
