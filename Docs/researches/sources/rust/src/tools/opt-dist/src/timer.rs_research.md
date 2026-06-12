# Research: sources/rust/src/tools/opt-dist/src/timer.rs

## Purpose
This module provides hierarchical timing for `opt-dist` stages and produces a formatted duration table for logs and GitHub Actions summaries.

## Important APIs/Data Structures
`Timer` wraps a root `TimerSection` and implements `Deref`/`DerefMut`. `TimerSection` stores a section name, child entries, and duration excluding child sections. `SectionEntry` is either a nested `TimerSection` or an externally supplied `Duration`.

## Control Flow
Callers create `Timer::new`, then wrap work in `TimerSection::section`. Each section logs start/end, measures wall-clock time with `SystemTime`, stores nested timings, and records exclusive duration by subtracting child totals. `format_stats` flattens the hierarchy, computes percentages against total duration, and renders a fixed-width table.

## Dependencies
It depends on `std::time::{Duration, SystemTime}`, `std::fmt::Write`, `humantime`, and `anyhow::Result` through the generic closure signature.

## Integration Points
`main.rs` uses this module to wrap PGO/BOLT/final-build/test stages. `metrics.rs` can add synthetic child durations such as Rustc and LLVM time into a `TimerSection`.

## Risks
`SystemTime::elapsed().unwrap()` can panic if system time moves backward. Percentage calculation divides by `total_duration.as_millis()`, so a near-zero total could produce invalid output. Exclusive duration uses saturating subtraction to tolerate child accounting discrepancies.

## Test/Build Signals
There are no direct tests in this file. Useful signals are `Section ... starts/ended` log lines and the final `Timer results` table.
