# Research: sources/ninja/src/build.cc

## Purpose

`build.cc` implements Ninja's core build execution engine. It turns dirty graph targets into a scheduled build plan, starts commands subject to pools and jobserver limits, processes completions, updates logs and dependency records, handles dyndep expansion, and cleans up interrupted outputs.

## Important APIs/Data Structures

- `DryRunCommandRunner` is an in-file `CommandRunner` implementation for `-n` builds.
- `Plan` tracks wanted edges with `Want` states, a priority ready queue, target order, and counts for command and wanted edges.
- `Builder` coordinates `State`, `BuildConfig`, `BuildLog`, `DepsLog`, `DiskInterface`, `Status`, `DependencyScan`, optional `Jobserver::Client`, and `CommandRunner`.
- `RunningEdgeMap` maps active edges to relative start times.
- `BuildResult` variants drive completion, interruption, jobserver-token, and finished states.

## Control Flow

`Builder::AddTarget()` recomputes dirtiness and asks `Plan` to recursively add the target and validation nodes. `Plan::PrepareQueue()` computes critical path weights, then schedules initially ready edges. `Builder::Build()` creates a real or dry-run command runner, marks the build started, repeatedly starts as much ready work as capacity allows, and waits for command completions or jobserver tokens. `StartEdge()` prepares output and depfile directories, records command start mtime through `.ninja_lock`, writes response files, and starts the subprocess. `FinishCommand()` extracts deps, emits status output, handles failures, restats outputs, updates the plan, removes response files, records build log entries, and writes deps log entries.

## Dependencies

The file depends on graph structures, dependency scanning, depfile parsing, CL include parsing, build/deps logs, disk interfaces, status reporting, jobserver clients, metrics, debug flags, exit status definitions, and utility functions.

## Integration Points

This is the central integration point between graph dirtiness analysis and actual command execution. It calls into `CommandRunner::factory()` for platform subprocess handling, `Status` for UI, `BuildLog` for command hashes and mtimes, `DepsLog` for header dependencies, `DependencyScan` for dirtiness/dyndep, `Pool` for pool capacity, and `Jobserver::Client` for external token control.

## Risks

Scheduling correctness depends on maintaining `want_`, `wanted_edges_`, pool state, ready queue state, and jobserver token ownership consistently. Dyndep loading can add newly discovered graph edges during a build and must recompute dirtiness without missing cycles. Restat propagation can remove work from the plan and must keep status counts correct. Cleanup after interruption deletes outputs only under specific mtime/depfile rules. Timing and mtime handling around `.ninja_lock` is platform-sensitive.

## Test/Build Signals

Relevant signals come from `build_test.cc`, dyndep tests, depfile parser tests, jobserver tests, and output tests. Runtime smoke signals include correct no-op detection, expected command ordering with pools, correct response/depfile cleanup, stable failure exit code propagation, and valid `.ninja_log`/`.ninja_deps` updates after successful builds.
