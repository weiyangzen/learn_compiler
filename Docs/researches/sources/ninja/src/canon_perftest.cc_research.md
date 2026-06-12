# Research: sources/ninja/src/canon_perftest.cc

## Purpose

`canon_perftest.cc` is a standalone microbenchmark for `CanonicalizePath()`. It measures repeated canonicalization of a representative long relative source path.

## Important APIs and Data Structures

- `CanonicalizePath(buf, &len, &slash_bits)` from `util.h` is the benchmark target.
- `GetTimeMillis()` supplies wall-clock timing.
- A fixed-size `char buf[200]`, mutable `len`, and `slash_bits` model the in-place API contract.
- `vector<int> times` collects five run durations for min, max, and average reporting.

## Control Flow

The program copies `kPath` into a mutable buffer, then performs five benchmark rounds. Each round invokes `CanonicalizePath()` two million times and records elapsed milliseconds. Afterward it scans the collected times and prints min, max, and average.

## Dependencies

The file depends on `util.h` for path canonicalization and timing, `metrics.h` indirectly for the benchmark build environment, and C headers for string copying and formatted output.

## Integration Points

This benchmark tracks the hot path used by manifest parsing, command-line target canonicalization, depfile canonicalization, and other path-normalization users in Ninja. It is not part of product behavior but helps detect performance regressions in `util.cc`.

## Risks

The benchmark mutates `buf` and `len` repeatedly without restoring them inside the inner loop, so it primarily measures repeated canonicalization of an already-normalized buffer after the first iteration. It uses a single path shape and wall-clock timing, so results are sensitive to CPU load and do not cover Windows path variants or unusual slash patterns.

## Test and Build Signals

The main signal is successful compilation as a perftest binary and stable printed timing across changes to `CanonicalizePath()`. It should be interpreted alongside functional path-canonicalization tests rather than as correctness coverage.
