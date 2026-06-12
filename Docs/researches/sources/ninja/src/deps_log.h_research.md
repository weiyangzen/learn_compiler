# Research: sources/ninja/src/deps_log.h

## Purpose

`deps_log.h` declares `DepsLog`, Ninja's persistent store for dynamically discovered dependencies such as compiler header includes.

## Important APIs and Data Structures

- `DepsLog::Deps` stores an output mtime, input count, and owned array of `Node*` dependencies.
- Writing API: `OpenForWrite()`, `RecordDeps()` overloads, and `Close()`.
- Reading API: `Load()`, `GetDeps()`, and `GetFirstReverseDepsNode()`.
- Maintenance API: `Recompact()` and static `IsDepsEntryLiveFor()`.
- Internal storage: `nodes_` for id-to-node mapping, `deps_` for id-to-deps mapping, `needs_recompaction_`, `file_`, and `file_path_`.

## Control Flow

The interface separates build-time appending from startup-time loading. Callers load the log into a `State`, query deps by output node, append new records as commands finish, and occasionally recompact the file to remove superseded or dead records.

## Dependencies

The header includes `load_status.h`, `timestamp.h`, standard `string`, `vector`, and `stdio.h`, and forward-declares `Node` and `State`.

## Integration Points

`DepsLog` connects command execution, depfile/MSVC dependency parsing, graph dirtiness checking, and stale dependency cleanup. Its `LoadStatus` return value lets startup distinguish missing logs, recoverable resets, and hard load errors.

## Risks

`Deps` owns a raw dynamic array and is owned by `DepsLog`, so update and destruction paths must avoid leaks and double frees. `Node::id()` is part of the log mapping contract. Recompaction and loading mutate node ids, making this class tightly coupled to `State`.

## Test and Build Signals

Expected signals are successful deps-log tests, build integration tests that exercise discovered dependencies across process-like reloads, and clean shutdown through `Close()`. Compile failures reveal API drift in `LoadStatus`, `TimeStamp`, `Node`, or `State` integration.
