# Research: sources/llvm-project/third-party/benchmark/src/benchmark_name.cc

## Purpose
Formats a `BenchmarkName` into the slash-separated benchmark name string used for filtering and reporting.

## Important APIs/Data Structures
Implements `BenchmarkName::str()`. Internal helper templates compute total string size and join string-like fields with a delimiter while skipping empty separators.

## Control Flow
`BenchmarkName::str()` joins `function_name`, `args`, `min_time`, `min_warmup_time`, `iterations`, `repetitions`, `time_type`, and `threads` with `/`, inserting delimiters only around non-empty components.

## Dependencies
Depends on `<benchmark/benchmark.h>` for `BenchmarkName` and standard string facilities.

## Integration Points
`BenchmarkInstance` populates `BenchmarkName`; registry filtering uses `str()` to match regexes; reporters use the same output for display and serialized run names.

## Risks
Any change to formatting is user-visible and can break existing `--benchmark_filter` expressions, dashboards, and golden-output tests. Empty-component handling must remain stable so optional fields do not create doubled delimiters.

## Test/Build Signals
Signals include unit tests or golden outputs for benchmark names with args, named args, time modes, repetitions, thread counts, and disabled-prefix filtering.
