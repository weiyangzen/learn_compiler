# Research: sources/rust/src/tools/features-status-dump/src/main.rs

## Purpose

Implements a CLI that collects compiler and library feature status and writes a pretty JSON file.

## Important APIs/Data Structures

`Cli` defines `--library-path`, `--compiler-path`, and `--output-path`. `FeaturesStatus` serializes two `HashMap<String, Feature>` values for language and library features.

## Control Flow

The program parses arguments, collects language features from compiler sources, collects library features from library sources, removes library entries that are already language features, creates the output directory, and writes pretty JSON.

## Dependencies

Depends on `anyhow`, `clap`, `serde`, `serde_json`, `tidy::features`, and `tidy::diagnostics::RunningCheck`.

## Integration Points

Integrates with Rust's tidy feature collection code and emits machine-readable output for build metrics or downstream dashboards.

## Risks

Incorrect paths produce collection or file errors. Filtering by feature name assumes language feature names should win over library names when duplicated.

## Test/Build Signals

Signals include successful execution with real `compiler/` and `library/` paths, creation of parent output directories, and valid pretty JSON containing both feature maps.
