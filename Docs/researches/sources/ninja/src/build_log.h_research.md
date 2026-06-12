# Research: sources/ninja/src/build_log.h

## Purpose

`build_log.h` declares the `.ninja_log` interface used to persist command hashes, timings, and output mtimes between Ninja runs.

## Important APIs/Data Structures

- `BuildLogUser` is an abstract callback provider with `IsPathDead()` for recompaction.
- `BuildLog` owns log entries, file state, pending recompaction state, and operations for open, record, close, load, lookup, write, recompact, and restat.
- `BuildLog::LogEntry` stores output, command hash, start/end times, and mtime, and provides `HashCommand()`.
- `Entries` is an `ExternalStringHashMap` from output path string pieces to `unique_ptr<LogEntry>`.

## Control Flow

Callers typically load the log at startup, query entries during dirty checks, call `OpenForWrite()` before a build, call `RecordCommand()` as edges finish, and call `Close()` at the end. Maintenance tools call `Recompact()` or `Restat()` to rewrite the file.

## Dependencies

The header depends on `hash_map.h`, `load_status.h`, `timestamp.h`, `util.h`, standard `stdio.h`, `memory`, and `string`. It forward-declares `DiskInterface` and `Edge`.

## Integration Points

The build log is shared by the build engine, dependency scanner, restat/recompact tools, and tests. Its command hashes are a core part of deciding whether an existing output is stale because the generating command changed.

## Risks

The map key refers to externally stored strings inside `LogEntry`, so entry ownership and key lifetime must stay aligned. `OpenForWriteIfNeeded()` is private, making lazy open semantics part of the implementation contract. Callers must supply a valid `BuildLogUser` when opening if recompaction may be needed.

## Test/Build Signals

Compilation verifies the interface, while `build_log_test.cc` exercises the declared methods. Runtime signals include stable `.ninja_log` contents, correct lookup by output, successful recompaction, and restat updating mtime fields.
