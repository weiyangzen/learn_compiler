# Research: sources/rust/src/ci/citool/src/cpu_usage.rs

## Purpose

This module loads CPU usage CSV files produced by CI and extracts numeric idle/usage samples for citool metrics upload.

## Important APIs and Data Structures

The public API is `load_cpu_usage(path: &Path) -> anyhow::Result<Vec<f64>>`.

## Control Flow

The function reads the CSV file as text, skips the header, parses each remaining row's numeric column as `f64`, and returns the collected samples for averaging by `main::upload_ci_metrics`.

## Dependencies

It depends on filesystem reading, path handling, `anyhow` context, and the CSV shape emitted by `src/ci/cpu-usage-over-time.py` (`Time,Idle`).

## Integration Points

`upload-build-metrics` calls this module before sending average CPU idle/usage data to Datadog.

## Risks

The parser is intentionally simple and will fail or misparse if the CSV format changes, rows are malformed, or the value column contains non-float data. It does not use a CSV library, so quoted fields are unsupported.

## Test and Build Signals

Signals are successful parsing of CI-generated CPU CSV files and correct average calculation in `upload_ci_metrics`.
