# Research: sources/ninja/src/deps_log.cc

## Purpose

`deps_log.cc` implements Ninja's append-only binary `.ninja_deps` log. It records discovered dependencies for outputs, reloads them on startup, recovers from partial writes, and recompacts stale records.

## Important APIs and Data Structures

- File format constants: `kFileSignature`, `kFileSignatureSize`, `kCurrentVersion`, and `kMaxRecordSize`.
- Writing APIs: `OpenForWrite()`, `RecordDeps()`, `RecordId()`, `OpenForWriteIfNeeded()`, and `Close()`.
- Reading/query APIs: `Load()`, `GetDeps()`, and `GetFirstReverseDepsNode()`.
- Maintenance APIs: `Recompact()`, `IsDepsEntryLiveFor()`, and `UpdateDeps()`.
- In-memory maps: `nodes_` maps ids to `Node*`, and `deps_` maps output ids to owned `Deps*`.

## Control Flow

`OpenForWrite()` records a path but defers file opening until the first write. `RecordDeps()` assigns ids to the output and inputs, compares against existing data to avoid redundant writes, appends a dependency record when needed, flushes it, and updates the in-memory map.

`Load()` opens the log, validates signature and version, then reads records sequentially. Path records create or look up `Node` objects and validate expected dense ids through a checksum. Dependency records reconstruct `Deps` arrays and replace older entries for the same output id. If reading stops on malformed or partial data, the file is truncated to the last complete record and the load reports success with a recovery warning.

`Recompact()` writes live dependency entries into a temporary log with reassigned ids, swaps the new in-memory maps into place, and replaces the original file content.

## Dependencies

The implementation depends on `deps_log.h`, `graph.h`, `metrics.h`, `state.h`, and `util.h`, plus C file APIs, errno, fixed-width integers, string operations, and platform-specific close-on-exec/truncate/replace helpers.

## Integration Points

`Builder` records discovered dependencies here after depfile or MSVC include parsing. Startup graph scanning queries this log to decide whether outputs are dirty. `CleanDead()` and recompaction use graph liveness to discard stale entries. The log shares `Node::id()` with the loaded state.

## Risks

The binary format assumes little direct validation beyond version, size, id bounds, and path-record checksum. Concurrent writers are detected only by dense-id mismatch and can force recovery. `Node::id()` is reused as log state, so recompaction resets ids before rewriting. Record-size limits protect buffers but reject unusually huge dependency lists. Recovery truncates data after the last complete record, which may force rebuilds.

## Test and Build Signals

Signals include deps-log unit/integration tests, `build_test.cc` cases for deps-log rebuild decisions, and successful recovery from corrupt or partial logs. Build signals include platform-specific truncate, replace, and close-on-exec support.
