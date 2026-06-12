# Research: sources/llvm-project/third-party/benchmark/src/console_reporter.cc

## Purpose
Implements human-readable console reporting for benchmark results.

## Important APIs/Data Structures
Implements `ConsoleReporter::ReportContext`, `PrintHeader`, `ReportRuns`, and `PrintRunData`. Uses `ConsoleReporter::OutputOptions`, `BenchmarkReporter::Run`, `UserCounters`, and `LogColor`.

## Control Flow
`ReportContext` prints basic context and configures color constraints. `ReportRuns` prints a header initially or whenever tabular counter names change, then prints each run. `PrintRunData` chooses colors and formatting for normal runs, skipped/error runs, Big-O/RMS aggregates, statistic aggregates, iterations, counters, rates, and labels.

## Dependencies
Depends on public benchmark API, checks, color printing, command-line flags, complexity string formatting, counter-name comparison, internal macros, string formatting, and timer unit helpers.

## Integration Points
Created by `benchmark.cc` when `--benchmark_format=console` or used by custom code through public reporter APIs. It consumes `Run` records from `BenchmarkRunner` and aggregate computations.

## Risks
Console output is formatting-sensitive and often covered by golden tests. Tabular mode needs consistent counter names or repeated headers. Windows color support only works with stdout; redirected streams disable color. Long benchmark or counter names can widen output substantially.

## Test/Build Signals
Signals include readable console output, correct skipped/error rows, color and no-color modes, tabular/non-tabular counters, Big-O/RMS formatting, and time-unit formatting.
