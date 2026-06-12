# Research: sources/llvm-project/third-party/benchmark/src/json_reporter.cc

## Purpose
Implements JSON serialization for benchmark context, run results, counters, aggregates, skipped/error states, and memory metrics.

## Important APIs/Data Structures
Defines helpers `StrEscape`, `FormatKV` overloads, and `RoundDouble`; implements `JSONReporter::ReportContext`, `ReportRuns`, `Finalize`, and `PrintRunData`; defines `MemoryManager::TombstoneValue`.

## Control Flow
`ReportContext` opens the JSON object, emits system/cpu/cache/load/library/custom context fields, and opens the benchmarks array. `ReportRuns` appends comma-separated run objects. `PrintRunData` emits common metadata, then normal timing, aggregate, Big-O, RMS, counters, memory, and label fields depending on run state. `Finalize` closes the array and object.

## Dependencies
Depends on public benchmark API, complexity helpers, string utilities, timer utilities, standard streams, formatting, math, and numeric limits.

## Integration Points
Created by `benchmark.cc` for JSON display or file output. It consumes global custom context from `benchmark.cc` and memory results produced by `benchmark_runner.cc`.

## Risks
JSON formatting is manual; escaping covers common control characters but schema changes affect downstream tools. NaN and Infinity are emitted as bare tokens rather than quoted strings, which some strict JSON parsers reject. The reporter maintains comma state with `first_report_`, so call sequencing matters.

## Test/Build Signals
Signals include parseable JSON for normal, aggregate, skipped, error, counter, memory, and custom-context runs; correct schema version fields; and proper finalization.
