# Research: sources/ninja/src/disk_interface.h

## Purpose

Declares the filesystem abstraction layer that lets production code use real disk access while tests substitute virtual or mock implementations.

## Important APIs/Data Structures

Defines `FileReader::Status`, abstract `FileReader::ReadFile`, abstract `DiskInterface` methods for `Stat`, `MakeDir`, `WriteFile`, `RemoveFile`, and `MakeDirs`, plus concrete `RealDiskInterface` with Windows-only cache and long-path state.

## Control Flow

Callers interact through virtual methods; `MakeDirs` is implemented once in the base using `Stat` and `MakeDir`, while `RealDiskInterface` supplies platform-backed behavior.

## Dependencies

Depends only on standard containers/strings and `timestamp.h`, keeping the header usable by graph, parser, depfile, and test code.

## Integration Points

The abstraction is the shared contract for parsers loading files, graph dirty checking, dep log tests, and virtual filesystems used by unit tests.

## Risks

Implementations must preserve the timestamp convention documented in the header or graph dirtiness will be wrong. `ReadFile` errors must distinguish not found from other failures.

## Test/Build Signals

Build signals are compile-time interface conformance and unit tests using both `RealDiskInterface` and custom `DiskInterface` implementations.
