# Research: sources/rust/src/tools/miri/bench-cargo-miri/serde2/src/main.rs

## Purpose

This benchmark deserializes a large embedded JSON buffer on both the main thread and a spawned thread, stressing serde parsing plus Miri's thread scheduling/runtime support.

## Important APIs and Data Structures

Important items are `JSON`, `DeriveStruct { buffer: Vec<i16> }`, `serde_json::from_str`, `std::thread::spawn`, and `JoinHandle::join`.

## Control Flow

`main` spawns a child thread that parses the JSON and unwraps the result, parses the same JSON on the main thread, then joins the child. Both parses must succeed for the program to complete.

## Dependencies

It depends on `serde`, `serde_json`, serde derive proc macros, standard allocation, and `std::thread`.

## Integration Points

The benchmark integrates with cargo-miri's support for dependency builds, proc macros, thread creation/joining, and JSON parsing under interpreted execution.

## Risks

The workload is sensitive to scheduler and threading changes in Miri. The embedded JSON remains the primary correctness input, and malformed edits produce panics in either thread.

## Test and Build Signals

Signals are successful `cargo run --locked` and `./miri bench`. Threading regressions can appear as join failures, panics, or large benchmark timing shifts.
