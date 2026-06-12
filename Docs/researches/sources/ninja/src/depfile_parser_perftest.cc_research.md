# Research: sources/ninja/src/depfile_parser_perftest.cc

## Purpose

`depfile_parser_perftest.cc` benchmarks depfile parsing on one or more real depfile inputs supplied on the command line.

## Important APIs and Data Structures

- It uses `ReadFile()` to load each depfile into a mutable `std::string`.
- Each repetition constructs `DepfileParser` and calls `Parse(&buf, &err)`.
- `GetTimeMillis()` times batches, and `vector<float> times` stores per-file microsecond averages.

## Control Flow

The program requires at least one filename. For each file, it doubles the repetition count from 1024 until a batch exceeds about 100 ms or reaches the cap. Each repetition rereads the file so the parser can mutate a fresh string. It reports per-file average parse time, then prints min, max, and average across all files.

## Dependencies

The file includes `depfile_parser.h`, `util.h`, and `metrics.h`, plus C standard headers for process and output support.

## Integration Points

This benchmark measures a hot path used after compiler commands produce depfiles. It is useful when changing scanner rules, string mutation behavior, or file-reading assumptions.

## Risks

The benchmark includes file I/O inside the timed loop, so results include read cost as well as parse cost. It depends on caller-provided input diversity and wall-clock timing. Parse failures abort the run before performance data is meaningful.

## Test and Build Signals

Expected signals are successful compilation, successful parsing of supplied depfiles, per-file timing lines, and an aggregate min/max/avg line. Correctness should still be validated with `depfile_parser_test.cc`.
