# Research: sources/ninja/src/clparser_perftest.cc

## Purpose

`clparser_perftest.cc` benchmarks `CLParser::Parse()` against a large realistic MSVC `/showIncludes` transcript from including `<iostream>`.

## Important APIs and Data Structures

- `perf_testdata` is a long CRLF-separated string of include lines.
- The benchmark repeatedly constructs `CLParser`, `output`, and `err`, then calls `Parse(perf_testdata, "", &output, &err)`.
- `GetTimeMillis()` supplies timing, and the loop limit doubles until elapsed time is large enough to report a stable average.

## Control Flow

The program starts at 1024 parses and doubles the repetition count up to a fixed cap. For each repetition it parses the same include transcript. Once a batch exceeds about two seconds, it prints total parse count, elapsed milliseconds, and average microseconds per parse.

## Dependencies

The file includes `clparser.h` and `metrics.h`, plus C standard headers for output and process support. It depends on the parser's default dependency prefix and system-include filtering.

## Integration Points

This perftest measures the cost of MSVC dependency extraction in builds that emit very large include trees. It complements functional tests by checking whether parser changes affect command completion overhead.

## Risks

The dataset is fixed to one old Visual Studio-style include tree and mostly system headers, so it does not cover arbitrary localized prefixes or non-system project headers. Timing is wall-clock based and should be compared on similar machines.

## Test and Build Signals

Successful compilation and a printed `Parse ... avg ...` line are the expected signals. A nonzero exit or printed parse error indicates a functional parser regression before performance can be interpreted.
