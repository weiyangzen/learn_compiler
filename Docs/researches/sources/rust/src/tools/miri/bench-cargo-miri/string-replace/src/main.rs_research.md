# Research: sources/rust/src/tools/miri/bench-cargo-miri/string-replace/src/main.rs

## Purpose

This benchmark embeds a JSON text file and replaces all occurrences of `female` with `male`, creating a deterministic string scanning and allocation workload.

## Important APIs and Data Structures

Important APIs are `include_str!`, `str::replace`, and `std::hint::black_box`. The main data structure is the borrowed static `&str` payload and the newly allocated replacement `String`.

## Control Flow

`main` binds the embedded JSON string, calls `.replace("female", "male")`, and passes the resulting `String` to `black_box` to prevent the compiler from discarding the work.

## Dependencies

It depends on the adjacent `data.json` file and standard string allocation/replacement APIs.

## Integration Points

The file integrates with cargo-miri benchmarks and exercises Miri's UTF-8 string traversal, allocation, and copy behavior.

## Risks

Changing the replacement strings or data file can change both allocation size and match count. Removing `black_box` may allow optimization to reduce the benchmark workload.

## Test and Build Signals

Signals are successful compile-time inclusion of `data.json` and benchmark completion under `cargo run --locked` and `./miri bench`.
