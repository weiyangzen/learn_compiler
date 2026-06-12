# Research: sources/rust/src/bootstrap/src/utils/exec.rs

## Purpose
`exec.rs` wraps `std::process::Command` for bootstrap. It provides consistent dry-run behavior, failure policy, output capture, command caching, streaming/deferred execution, delayed failure reporting, and command profiling.

## Important APIs and Data Structures
`BehaviorOnFailure` controls failure handling: exit, delay, or ignore. `OutputMode` selects inherited versus piped stdout/stderr. `CommandFingerprint` captures program, args, env overrides, and cwd for formatting, caching, tracing, and profiling. `BootstrapCommand` is the command builder wrapper with a drop bomb to catch unexecuted commands. `ExecutionContext` stores dry-run mode, verbosity, fail-fast behavior, delayed failures, command cache, and profiler.

`CommandOutput` stores process status plus optional captured stdout/stderr. `DeferredCommand` represents a spawned or cached command that must be waited. `StreamingCommand` exposes stdout/stderr pipes while the child is running. `CommandProfiler` records executions and cache hits and writes a duration summary.

## Control Flow
Callers create commands with `command` or `BootstrapCommand::new`, add args/env/cwd, optionally mark failure behavior, caching, or dry-run execution, then call a run/start/stream method. `ExecutionContext::start` fingerprints the command, returns cached output when available, handles dry-run by returning a deferred no-op, otherwise spawns the child with selected stdout/stderr modes. `DeferredCommand::wait_for_output` waits, converts output, caches successful configured results, records profiler data, and delegates failure reporting to `finish_process`.

`finish_process` marks the command executed, handles spawn/wait/runtime failure distinctions, builds a detailed error message with creation/execution locations, captured streams, and optional backtrace, then exits, delays, or ignores according to behavior and fail-fast mode.

## Dependencies
The module depends on `build_helper::drop_bomb`, `build_helper::exit`, `DryRun`, the crate `PathBuf` re-export, `t!`, standard process APIs, synchronization primitives, backtrace APIs, and filesystem writers for profiling output.

## Integration Points
`Build`, `Config`, `helpers::git`, `channel`, `cc_detect`, and many build steps use `BootstrapCommand` and accept anything `AsRef<ExecutionContext>`. `Build::build` runs a dry-run self-check by mutating the execution context and later calls `report_failures_and_exit`. Optional tracing uses command fingerprints for span labels.

## Risks
Command caching keys include only explicit env modifications, not the entire inherited environment. Captured output access panics if the stream was not captured or is invalid UTF-8. Commands must be executed or explicitly marked, or the drop bomb panics. Dry-run returns successful default output, so code must opt into `run_in_dry_run` for commands needed during setup. Long captured outputs can make failure messages large.

## Test and Build Signals
No listed companion tests target this file directly. Runtime signals include verbose `running:` lines, `Cache hit:` lines, delayed-failure summaries, immediate exits on failed commands, and optional command profiler reports sorted by max duration.
