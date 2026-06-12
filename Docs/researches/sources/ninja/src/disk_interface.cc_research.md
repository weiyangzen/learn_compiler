# Research: sources/ninja/src/disk_interface.cc

## Purpose

Implements the concrete filesystem adapter used by Ninja to stat, read, write, create, and remove files and directories behind the `DiskInterface` abstraction.

## Important APIs/Data Structures

Key internals are `DirName`, platform `MakeDir`, Windows `StatSingleFile`, `StatAllFilesInDir`, `TimeStampFromFileTime`, and methods on `RealDiskInterface`: `Stat`, `WriteFile`, `ReadFile`, `MakeDir`, `RemoveFile`, and `AllowStatCache`.

## Control Flow

`DiskInterface::MakeDirs` recursively stats parent directories and creates missing ancestors. `RealDiskInterface::Stat` records a metric, handles Windows long paths/cache or POSIX `stat`, maps missing paths to timestamp 0, and reports other errors via `err`.

## Dependencies

Depends on C/POSIX file APIs, Win32 APIs under `_WIN32`, `timestamp.h`, `metrics.h`, and `util.h` helpers for errors and file reading.

## Integration Points

Feeds file mtimes to `Node::Stat` and `DependencyScan`, reads manifest/deps/dyndep/depfile content via `FileReader`, and backs clean/remove/write operations elsewhere in Ninja.

## Risks

Return-value conventions are overloaded: 0 means missing, -1 means stat error, and positive timestamps can be synthetic. Windows cache is case-insensitive and can become stale if reused across mutations.

## Test/Build Signals

Covered by `disk_interface_test.cc` for missing paths, bad paths, symlinks, directory creation, removal, and graph stat order. POSIX and Windows branches require platform-specific builds.
