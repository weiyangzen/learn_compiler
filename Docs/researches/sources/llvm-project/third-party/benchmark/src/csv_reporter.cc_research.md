# Research: sources/llvm-project/third-party/benchmark/src/csv_reporter.cc

## Purpose
Implements CSV output for benchmark reports.

## Important APIs/Data Structures
Defines static base column list `elements`, helper `CsvEscape`, and implements `CSVReporter::ReportContext`, `ReportRuns`, and `PrintRunData`.

## Control Flow
The first `ReportRuns` call scans counters to build a stable header, prints base columns plus user counter columns, and marks the header printed. Later calls verify no new user counter names appear after the header. Each run prints escaped name, iterations, adjusted times, units or Big-O label, throughput counters, label, error fields, and user counters.

## Dependencies
Depends on public benchmark API, `check.h`, complexity string formatting, string utilities, and timer unit helpers.

## Integration Points
Created by `benchmark.cc` for `--benchmark_format=csv` or `--benchmark_out_format=csv`. It consumes the same `BenchmarkReporter::Run` records as other reporters.

## Risks
CSV header stability means counters that appear only in later reporting batches trigger a check. The code treats `bytes_per_second` and `items_per_second` as special base columns rather than user counters. CSV schema changes can break downstream parsers.

## Test/Build Signals
Signals include correctly escaped names/labels/messages, stable headers with user counters, skipped/error row formatting, Big-O/RMS rows, and compatibility with file output.
