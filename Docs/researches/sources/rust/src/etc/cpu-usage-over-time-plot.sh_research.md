# Research: sources/rust/src/etc/cpu-usage-over-time-plot.sh

## Purpose

This shell script visualizes CI CPU usage over time for a specific Rust build. It downloads a `cpu-<builder>.csv` artifact from the `rust-lang-ci2` S3 bucket and feeds it into `gnuplot` to create a PNG graph named `<builder>-<commit>-cpu-usage-plot.png`.

## Important APIs/Data Structures

- Positional argument 1 is the full commit SHA.
- Positional argument 2 is the CI builder name.
- `bucket=rust-lang-ci2` fixes the S3 bucket used for artifact retrieval.
- `curl -O` downloads `https://rust-lang-ci2.s3.amazonaws.com/rustc-builds/$commit/cpu-$builder.csv`.
- The inline `gnuplot` program sets time-series parsing, labels, grid, output dimensions, and three plotted series: average line, points, and smoothed Bezier curve.
- The CSV's first column is interpreted as timestamp and the second column is transformed with `100-$2`, implying the raw CSV stores non-used or idle CPU percentage.

## Control Flow

The script first validates that exactly two arguments were provided. On mismatch, it prints expected usage and exits with status 1. It then enables `set -ex`, assigns the commit and builder values, downloads the CSV, and runs a here-document through `gnuplot`.

Inside `gnuplot`, it configures time parsing, output format, and a constant average function `f(x) = mean_y`. It fits that function to the transformed CPU data, adds an average label, and plots the average, raw points, and smoothed curve. After plotting completes, the downloaded CSV is deleted.

## Dependencies

- `/bin/bash`.
- Network access to the Rust CI S3 bucket.
- `curl`.
- `gnuplot` with fitting support.
- A CSV artifact whose filename and column layout match the script's assumptions.

## Integration Points

- Used manually by Rust contributors investigating CI machine utilization.
- Reads artifacts produced by CI under `rustc-builds/<commit>/cpu-<builder>.csv`.
- Produces a local PNG suitable for inspection or sharing during CI performance triage.

## Risks

- The script assumes the S3 path, bucket name, filename convention, and CSV schema are stable.
- `set -e` makes missing tools, failed downloads, or failed fits stop the script immediately.
- The output filename contains both builder and commit, but the downloaded intermediate file only contains the builder. Concurrent runs in the same directory for the same builder can collide.
- Cleanup only happens after successful plotting; failed commands can leave the CSV behind.
- Because `gnuplot` receives shell-expanded variables, unusual builder names could affect filenames or plot labels.

## Test/Build Signals

- There is no repository build integration in this file.
- A smoke test requires a known commit/builder pair with an available CPU CSV and local `gnuplot`.
- Expected success signals are a generated PNG and removal of `cpu-<builder>.csv`.
- Expected failure signals include the explicit argument-count message, `curl` failure, or `gnuplot` fit/plot errors.
