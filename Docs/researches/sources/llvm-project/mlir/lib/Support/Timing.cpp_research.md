# Research: sources/llvm-project/mlir/lib/Support/Timing.cpp

## Purpose
Implements MLIR timing infrastructure, including identifier uniquing, timer trees, text/JSON output, and command-line configuration.

## Important APIs/data structures
`TimingManagerImpl` uniques identifiers. `OutputTextStrategy` and `OutputJsonStrategy` print timing records. `TimerImpl` tracks wall/user time, nested children, async children, and reporting. `DefaultTimingManager` owns the root timer and options.

## Control Flow
Identifiers use thread-local cache plus reader/writer locks. Timers start/stop with `steady_clock`, nest by unique IDs, merge async child timers on finalize, and print as list or tree. Command-line helpers register and apply `mlir-timing`, display mode, and output format options.

## Dependencies
Depends on MLIR timing/thread-local cache headers, LLVM statistics, command-line, managed static, RW mutex, threading, formatting, and raw streams.

## Integration Points
Used by pass managers and tools to collect and report timing data across nested and parallel work.

## Risks
`finalize` must run only after async timer users are done. JSON output is manually formatted, so escaping/format changes require care. The destructor prints when enabled, which can surprise owners if lifetime is not controlled.

## Test/build signals
Tests should cover disabled mode, list/tree modes, JSON/text output, nested timers, async timer merging, and command-line option application.
