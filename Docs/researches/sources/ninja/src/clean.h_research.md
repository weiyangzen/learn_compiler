# Research: sources/ninja/src/clean.h

## Purpose

`clean.h` declares `Cleaner`, the object that implements Ninja's clean commands over the build graph and build log.

## Important APIs and Data Structures

- Construction: `Cleaner(State* state, const BuildConfig& config, DiskInterface* disk_interface)`.
- Public cleaning APIs: `CleanTarget(Node*)`, `CleanTarget(const char*)`, `CleanTargets()`, `CleanAll()`, `CleanRule(const Rule*)`, `CleanRule(const char*)`, `CleanRules()`, and `CleanDead()`.
- Status helpers: `cleaned_files_count()` and `IsVerbose()`.
- Internal state includes the graph `State`, immutable `BuildConfig` reference, `DyndepLoader`, removed-path set, cleaned-node set, file counter, disk interface, and status code.

## Control Flow

The header exposes a single object with multiple entry points for different command-line clean modes. Private helpers separate filesystem deletion, reporting, deduplication, auxiliary depfile/rspfile deletion, recursive target traversal, rule scanning, reset, and dyndep loading.

## Dependencies

The header includes `build.h`, `dyndep.h`, and `build_log.h`, and forward-declares `State`, `Node`, `Rule`, and `DiskInterface`. It also depends on standard `set` and `string` containers.

## Integration Points

`Cleaner` bridges command-line clean tools with the build graph, dynamic dependencies, build-log stale-output data, and filesystem abstraction. The `BuildConfig` reference controls quiet, verbose, and dry-run reporting semantics.

## Risks

The constructor stores raw pointers and a config reference, so caller lifetime must exceed the cleaner. The public APIs mix `Node*`, C strings, and arrays of mutable `char*`, making target canonicalization and null handling important. The removed and cleaned sets are per-operation state that must be reset correctly.

## Test and Build Signals

The main signal is `clean_test.cc` passing against this interface. Compile-time signals include any breakage in callers that instantiate `Cleaner` or rely on the `Clean*` overloads.
