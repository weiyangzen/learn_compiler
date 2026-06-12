# Research: sources/rust-bindgen/bindgen/time.rs

## Purpose
This file provides a small RAII timer used to measure bindgen phase durations and print timing information on drop.

## Important APIs/data structures
`Timer<'a>` stores whether to output, a borrowed phase name, and an `Instant` start time. Public APIs are `Timer::new`, `Timer::with_output`, and `Timer::elapsed`; `Drop` triggers private `print_elapsed`.

## Control flow
Creating a timer captures `Instant::now`. Callers can disable output through `with_output(false)`. When the timer goes out of scope, `Drop::drop` calls `print_elapsed`, computes milliseconds from seconds and nanoseconds, and writes a formatted line to stderr.

## Dependencies
It uses `std::time::{Duration, Instant}` and `std::io::{self, Write}`.

## Integration points
The timer backs the bindgen `time_phases` option and any phase-scoped measurement blocks that conditionally instantiate it.

## Risks
The stderr write uses `expect`, so an unexpected write failure panics. Output format is intentionally arbitrary and not a stable API. Timing is scope-based, so moving timer ownership can change measured boundaries.

## Test/build signals
Build checks catch API drift. Runtime signals are stderr timing lines when phase timing is enabled and absence of output when disabled.
