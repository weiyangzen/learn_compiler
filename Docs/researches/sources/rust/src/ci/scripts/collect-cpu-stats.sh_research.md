# Research: sources/rust/src/ci/scripts/collect-cpu-stats.sh

## Purpose
This script starts background CPU usage collection for CI metrics.

## Important APIs/Data Structures
It writes output to `build/cpu-usage.csv` by running `python3 src/ci/cpu-usage-over-time.py`.

## Control Flow
The script creates `build`, starts the Python collector in the background, redirects all output to the CSV file, and exits immediately.

## Dependencies
It depends on Python 3 and the `src/ci/cpu-usage-over-time.py` script.

## Integration Points
`upload-artifacts.sh` later copies `build/cpu-usage.csv` into uploaded artifacts as `cpu-${CI_JOB_NAME}.csv`.

## Risks
Because it backgrounds the collector without storing a PID, lifecycle is managed by job termination. Collector failures may only be visible in the CSV/output file.

## Test/Build Signals
The main signal is a populated `build/cpu-usage.csv` available at artifact upload time.
