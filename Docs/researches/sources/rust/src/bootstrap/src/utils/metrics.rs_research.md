# Research: sources/rust/src/bootstrap/src/utils/metrics.rs

## Purpose
`metrics.rs` collects optional build and test profiling data and persists it as `build/metrics.json` for build performance and CI investigations. The module is compiled only when the `build-metrics` feature/configuration is active.

## Important APIs and Data Structures
`BuildMetrics` owns `MetricsState` in a `RefCell`. Public crate APIs include `init`, `enter_step`, `exit_step`, `begin_test_suite`, `record_test`, and `persist`. `MetricsState` tracks finished and running steps, `sysinfo::System`, timers, and invocation start time. `StepMetrics` stores step type, debug representation, CPU usage time, exclusive duration, child steps, and test suites. `CURRENT_FORMAT_VERSION` gates compatibility of existing JSON files.

## Control Flow
`enter_step` ignores dry runs, collects parent stats if nested, refreshes CPU usage, starts a timer, and pushes a new running step. `exit_step` collects stats, pops the current step, then either stores it as a finished root or attaches it to the parent and restarts parent timing. Test-suite and test-recording methods append test metadata to the current running step.

`persist` asserts no steps remain running, reads any existing compatible metrics file, appends a new invocation with command line, start time, duration, and prepared child nodes, gathers system and CI metadata, then writes JSON. Incompatible existing format versions are discarded with a warning.

## Dependencies
The module depends on `Build`, `Builder`, `Step`, `t!`, `build_helper::metrics` JSON types, `build_helper::ci::CiEnv`, `serde_json`, `serde_derive`, and `sysinfo`.

## Integration Points
`Build` conditionally owns `BuildMetrics`, builder step execution calls enter/exit hooks, `render_tests` records test outcomes when metrics are enabled, and `Build::build` persists metrics at the end. CI metadata is populated from GitHub Actions environment variables when applicable.

## Risks
The code assumes CPU information is available and indexes `system.cpus()[0]`. CPU utilization divides by exclusive duration, so near-zero durations can produce unstable values. `record_test` panics if no test suite was begun. Existing metrics files with incompatible format versions are overwritten. The `RefCell` design assumes single-threaded access from bootstrap orchestration.

## Test and Build Signals
No listed tests target this file. Build signals include `build/metrics.json`, compatibility warnings for old formats, panics for unbalanced step enter/exit or test recording without a suite, and CI metadata presence when `GITHUB_WORKFLOW_RUN_ID` and `GITHUB_REPOSITORY` are set.
