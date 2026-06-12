# Research: sources/rust/src/bootstrap/src/utils/render_tests.rs

## Purpose
`render_tests.rs` runs libtest in JSON mode and reconstructs human-readable output for bootstrap. This lets bootstrap extract granular test metadata while still showing output similar to libtest's native renderer.

## Important APIs and Data Structures
`add_flags_and_try_run_tests` appends `-- -Z unstable-options --format json` and delegates to `try_run_tests`. `try_run_tests` handles fail-fast versus delayed failure policy. `run_tests` starts a streaming command, renders stdout, waits for status, and returns success.

`Renderer` owns the child stdout reader, failure and benchmark collections, test counters, CI progress state, and a `Builder` reference. Deserialization enums and structs model libtest JSON: `Message`, `SuiteMessage`, `TestMessage`, `BenchOutcome`, `TestOutcome`, `SuiteOutcome`, and doctest `Report`. `Outcome` renders colored short, long, and CI-specific status text.

## Control Flow
The normal path starts a command with stdout captured. If `stream` is true, bytes are copied directly to stdout. Otherwise `render_all` reads newline-delimited output, attempts JSON deserialization, passes parsed messages to `render_message`, and falls back to printing non-JSON lines. Suite start resets counters; test messages render verbose, CI, or terse output based on config; failures and benchmarks are collected for summary sections; suite completion prints failure details, benchmark details, and final counts.

Ignored tests with message `up-to-date` increment a separate counter and produce a final help message. With build metrics enabled, each test outcome is also recorded into the active metrics test suite.

## Dependencies
The module depends on `Builder`, `BootstrapCommand`, `termcolor`, `serde_derive`, standard I/O, process stdout handles, and optional `build_helper::metrics` through feature-gated code.

## Integration Points
Test build steps call these helpers when they need JSON-mode libtest output. The delayed failure path integrates with `ExecutionContext`. Colored output flows through `Build::colored_stdout` via `Builder`. Metrics integration connects test outcomes to `metrics.rs`.

## Risks
The renderer assumes libtest emits newline-delimited JSON for structured messages. Non-JSON output is passed through, which supports `--nocapture` but can interleave with rendered status. The up-to-date ignore detection depends on a specific reason string. CI progress logging increments in 10 percent thresholds and can be skewed by counts. `Renderer` is tied to `ChildStdout`, so unit testing without a child process is harder.

## Test and Build Signals
No listed tests target this module. Runtime signals include reconstructed terse dots, verbose `test ... ok` lines, CI progress lines, failure summaries, benchmark summaries, doctest timing reports, delayed failure records, and metrics test records when enabled.
