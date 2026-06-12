# Research: sources/ninja/src/graph_test.cc

## Purpose

Provides broad unit coverage for graph semantics, dependency scanning, command expansion, dyndep integration, validations, phony behavior, and priority queues.

## Important APIs/Data Structures

Uses `GraphTest` with `StateTestWithBuiltinRules`, `VirtualFileSystem`, and `DependencyScan`, plus `Plan`, `CommandCollector`, `InputsCollector`, `BuildLog`-adjacent behavior, and direct `Edge`/`Node` inspection.

## Control Flow

Tests parse small manifests, create virtual files with controlled mtimes, run `RecomputeDirty` or `LoadDyndeps`, and assert dirty bits, outputs readiness, edge input/output arrays, exact errors, command strings, and priority order.

## Dependencies

Depends on `graph.h`, `build.h`, `command_collector.h`, and `test.h`.

## Integration Points

Acts as the behavioral specification for `graph.cc` and protects interactions with depfiles, dyndeps, phony targets, validations, command escaping, and scheduling priority.

## Risks

Large scope means failures can originate in parser, filesystem, or graph code. Some Windows decanonicalization expectations are platform-guarded and need Windows builds for coverage.

## Test/Build Signals

Run with the unit test binary; pass signals include exact cycle diagnostics, correct dirty flags, stable command strings, and expected queue ordering.
