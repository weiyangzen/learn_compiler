# Research: sources/ninja/src/build_test.cc

## Purpose

`build_test.cc` is the broad unit-test suite for Ninja's build planning and execution layer. It exercises `Plan`, `Builder`, build-log/deps-log interactions, depfile handling, rspfile cleanup, dyndep discovery, validation edges, pools, failure policy, and status formatting.

## Important APIs and Data Structures

- Fixtures: `PlanTest`, `BuildTest`, `BuildWithLogTest`, `BuildDryRun`, `BuildWithQueryDepsLogTest`, and `BuildWithDepsLogTest`.
- Test helpers: `CompareEdgesByOutput`, `PlanTest::FindWorkSorted()`, `PlanTest::PrepareForTarget()`, `FakeCommandRunner`, and `SafeRelease`.
- Core objects under test include `Plan`, `Builder`, `BuildConfig`, `BuildStatus`, `BuildLog`, `DepsLog`, `State`, `Node`, `Edge`, and virtual filesystem helpers from `test.h`.
- The file uses fake command execution to force deterministic command completion, output mtimes, depfile content, rspfile creation/removal, and failure scenarios.

## Control Flow

The first block focuses on `Plan`: manifests are parsed, nodes are manually marked dirty, targets are added, the queue is prepared, and tests repeatedly call `FindWork()` and `EdgeFinished()` to verify scheduling. Pool tests assert concurrency limits and release behavior.

The main `BuildTest` fixture constructs a `Builder` with a fake command runner and virtual filesystem. Each test parses a small manifest, seeds filesystem state or logs, invokes `builder_.AddTarget()` and `builder_.Build()`, then checks executed commands, dirty state, mtimes, produced logs, and cleanup side effects.

Later sections layer in persisted `BuildLog` and `DepsLog` state, simulate multiple builds across fresh `State` objects, and verify rebuild decisions after failures, restat, depfile changes, discovered dependencies, and dyndep-loaded graph mutations.

## Dependencies

This test file includes `build.h`, `build_log.h`, `build_result.h`, `deps_log.h`, `exit_status.h`, `graph.h`, `status_printer.h`, and `test.h`. It depends heavily on manifest parsing helpers, virtual filesystem behavior, fake time/mtime handling, and the build graph data model.

## Integration Points

The tests connect the scheduler to command execution, depfile parsing, deps-log persistence, build-log command hashes, filesystem stat/remove/write behavior, dyndep loading, validation edges, pools, phony edges, and status output. The `BuildWithDepsLogTest` cases are especially important integration coverage between `Builder`, `DepsLog`, and the dependency scanner.

## Risks

Because many tests manually mark nodes dirty, they can miss regressions in the dirtiness scanner unless paired with graph/scanner tests. Fake command execution is deterministic but differs from subprocess timing and real filesystem races. The large fixture also couples many behaviors together, so a failure can indicate planner, builder, parser, log, or filesystem regressions rather than a single isolated module.

## Test and Build Signals

Strong signals are the full Ninja unit-test binary passing this file, especially cases named around depfiles, deps logs, restat, dyndep, validation, and rspfiles. Build signals include successful compilation of the fake runner against the current `CommandRunner` interface and clean linkage with build-log/deps-log objects.
