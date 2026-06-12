# Research: sources/rust/src/tools/opt-dist/src/metrics.rs

## Purpose
This module imports bootstrap `metrics.json` data and records rustc/LLVM build-step durations into the local optimization timer.

## Important APIs/Data Structures
`load_metrics(path: &Utf8Path) -> anyhow::Result<BuildStep>` reads and deserializes `JsonRoot`, takes the newest invocation, and converts it to `BuildStep`. `record_metrics(metrics: &BuildStep, timer: &mut TimerSection)` extracts LLVM and Rustc durations and logs formatted metrics.

## Control Flow
Metrics loading reads bytes, parses JSON, pops the last invocation, and errors if no invocation exists. Recording finds all `bootstrap::llvm::Llvm` and `bootstrap::compile::Rustc` steps, sums durations, subtracts LLVM time from rustc time because LLVM is nested in rustc, conditionally adds nonzero durations, then logs the formatted build-step table.

## Dependencies
It depends on `build_helper::metrics::{BuildStep, JsonRoot, format_build_steps}`, `camino::Utf8Path`, `std::time::Duration`, and `crate::timer::TimerSection`.

## Integration Points
The module is intended to enrich `opt-dist` timing reports with bootstrap's own structured metrics. It writes into `TimerSection`, whose summary can later be emitted to logs or GitHub Actions summaries.

## Risks
The `pop()` call assumes the most recent invocation is last in the JSON array. Rustc duration accounting depends on the LLVM step type names and nested-step semantics staying stable in bootstrap metrics.

## Test/Build Signals
There are no local tests in this file. Runtime signals are log output under `Build step durations` and the presence of `LLVM`/`Rustc` child durations in timer summaries.
