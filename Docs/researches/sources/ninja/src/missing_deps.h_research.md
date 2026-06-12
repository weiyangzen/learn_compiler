# Research: sources/ninja/src/missing_deps.h

## Purpose
Declares the missing-dependency scanner API and default printer for the `missingdeps` tool.

## Important APIs/Data Structures
- `MissingDependencyScannerDelegate::OnMissingDep` is the reporting callback.
- `MissingDependencyPrinter` prints missing dependency messages and stats.
- `MissingDependencyScanner` owns references to `DepsLog`, `State`, `DiskInterface`, and delegate.
- Public sets expose collected analysis state for tests.

## Control Flow
The scanner API lets callers process one or more root nodes, print aggregate stats, query whether missing deps were found, process explicit dep node arrays, and query edge reachability.

## Dependencies
Forward-declares graph, log, disk, rule, and state types; includes STL containers.

## Integration Points
Consumed by `ninja.cc` and `missing_deps_test.cc`.

## Risks
The scanner stores raw pointers and assumes referenced graph/log/disk objects outlive it. Public mutable state is useful for tests but weakens encapsulation.

## Test/Build Signals
Compile coverage plus `missing_deps_test.cc` validate API behavior and state updates.
