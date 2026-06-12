# Research: sources/ninja/src/build_log_perftest.cc

## Purpose

`build_log_perftest.cc` creates a large synthetic `.ninja_log` modeled after Chromium command lengths and measures repeated load times for performance regression tracking.

## Important APIs/Data Structures

- `NoDeadPaths` implements `BuildLogUser` and marks no outputs dead.
- `WriteTestData()` creates a large build log by generating rules and build edges, then recording 30,000 commands.
- `kRuleSize` approximates 4 KiB command lines.
- `times` collects measured load durations across repetitions.

## Control Flow

The program writes test data to `BuildLogPerfTest-tempfile`, warms the disk cache with one load, loads the log five more times while measuring elapsed milliseconds with `GetTimeMillis()`, prints each duration, summarizes min/max/average, deletes the temporary file, and exits zero on success.

## Dependencies

It depends on `BuildLog`, graph and manifest parser code, `State`, utilities, metrics, and POSIX unlink support through `platformAwareUnlink`. It uses `ManifestParser::ParseTest()` because parser-created rules match normal Ninja rule construction.

## Integration Points

This benchmark exercises the real `BuildLog::RecordCommand()` and `BuildLog::Load()` paths used by Ninja startup. It complements functional build log tests with a large-file workload.

## Risks

Performance numbers are environment-dependent and intentionally printed rather than asserted. The generated file can be large, so disk speed and cache state matter. Failures in manifest parsing or log writing abort the benchmark. The workload models one historical command-length distribution and may not represent all projects.

## Test/Build Signals

Build and run the perftest binary. Expected output is five `<n>ms` lines and a `min max avg` summary, followed by removal of `BuildLogPerfTest-tempfile`. Nonzero exit or stderr messages indicate setup or load failures.
