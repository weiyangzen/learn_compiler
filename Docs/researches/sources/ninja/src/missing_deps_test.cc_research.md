# Research: sources/ninja/src/missing_deps_test.cc

## Purpose
Unit-tests missing dependency detection over small synthetic graphs and deps-log entries.

## Important APIs/Data Structures
- `MissingDependencyScannerTest` fixture owns `State`, `DepsLog`, `VirtualFileSystem`, rules, delegate, and scanner.
- Helpers build graph edges, record deps-log relationships, process roots, and assert scanner state.

## Control Flow
Tests create initial generator and compile edges, optionally record dep-log dependencies and graph edges, process all root nodes, then assert whether missing deps were reported. Scenarios cover direct fixes, indirect fixes, cyclic dep-log relationships, and graph cycles.

## Dependencies
Depends on `deps_log.h`, `graph.h`, `missing_deps.h`, `state.h`, and `test.h`.

## Integration Points
Protects `ninja -t missingdeps` behavior and scanner assumptions around graph reachability.

## Risks
The fixture writes a temp deps-log file in the current directory. The delegate suppresses output, so tests inspect internal scanner sets directly.

## Test/Build Signals
Passing tests signal correct detection of generated-header depfile hazards and correct non-reporting when graph paths exist.
